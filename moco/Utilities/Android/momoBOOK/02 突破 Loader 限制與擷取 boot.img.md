---
title: 突破 Loader 讀取限制：Maskrom 與 boot.img 擷取
description: 追查 Rockchip Loader 模式回傳 0xCC 的底層原因，解決 Apple Silicon Mac Maskrom 列舉卡住問題，並透過 RAM-only 修補版 usbplug 安全備份 boot.img
tags:
  - Android
  - momoBOOK
  - RK3566
  - rkdeveloptool
  - Maskrom
  - macOS
sidebar_position: 20
sidebar_label: 02 突破 Loader 限制與擷取 boot.img
date_created: 2026-11-29T00:00:00.000Z
date_updated: 2026-11-29T00:00:00.000Z
---

# 突破 Loader 讀取限制：Maskrom 與 boot.img 擷取

因為 momoBOOK 在未取得 Root 前無法從 Android 內部直接讀取 `/dev/block/by-name/boot_b`（`Permission denied`），必須從底層刷機模式將原廠 `boot_b.img` 備份出來。這一步卻是整個改機過程中最多硬體與工具坑的地方——本篇完整記錄從 `0xCC` 假資料、Fastboot 無回應、Apple Silicon USB 列舉問題，到最後以 **RAM-only 修補版 Loader** 無損讀出完整分區的過程。

---

## 第一個坑：Loader 模式 `rkdeveloptool rl` 只吐出 `0xCC`

執行 `adb reboot loader` 進入 Rockchip Loader 模式（USB `0x2207:0x350a`）後，用 `rkdeveloptool rl 0x44000 196608 boot_b.img` 讀出來的 96 MiB 檔案內容竟然全部是 `0xCC`（`cccccccc...`）。

實測跨不同 LBA 區段讀取（每次只讀 2 sectors）後，發現了一個精確的斷層線：

| 分區／位址 | LBA (Hex) | 讀出結果 |
|---|---|---|
| 主 GPT (`0x0`) | `0x00000` | 真實資料（`EFI PART`） |
| IDB / SPL (`0x40`) | `0x00040` | 真實資料（`RKNS`） |
| `uboot_a` / `uboot_b` | `0x04000` / `0x06000` | 真實資料（`d00dfeed` FIT 映像） |
| `dtbo_a` | `0x0F000` | 真實資料（`d7b7ab1e`） |
| 邊界測試 | `0x0FFFE` | 真實資料 |
| **邊界測試** | **`0x10000` (32 MiB)** | **全 `0xCC`** |
| `dtbo_b` / `vbmeta_a/b` / `boot_a/b` | `0x11000`～`0x44000` | **全 `0xCC`** |

### 反組譯 `uboot_b` 找出確切原因

因為 `uboot_b`（`0x06000`）小於 `0x10000`，我們直接將它完整讀出，用 `llvm-objdump` 反組譯內部的 `U-Boot 2017.09` AArch64 程式，在 `0xa12b58` 找到 Rockusb `ReadLBA` 包裝函式：

```text
a12b70: f140409f    cmp   x4, #0x10, lsl #12    // 比較 (start + count) 與 0x10000 (32 MiB)
a12b74: 54000149    b.ls  0xa12b9c              // <= 0x10000 才真正讀 eMMC
a12b7c: 52801981    mov   w1, #0xcc             // 超過則呼叫 memset(buf, 0xcc, count << 9)
a12b88: 94029a8c    bl    0xab95b8
```

這就是 Rockchip U-Boot 的 `Read Secure Mode` 保護機制：U-Boot 在 Loader 模式下故意不回報錯誤，而是把 32 MiB 之後的讀取請求靜默填充 `0xCC` 回傳。

### 順帶確認 Fastboot 不可行

從備份出的 `uboot_b` 檢視字串，確認內建 Fastboot 僅有 `getvar:` / `download:` / `upload` / `continue` / `set_active` / `flashing` / `oem`，**沒有支援讀取分區的 `fastboot fetch`**，且在實機進入 `fastboot`（`0x18d1:0xd00d`）後於 Mac 上測試指令皆逾時無回應（長按電源鍵 10～15 秒可強制重開機退出）。

---

## 第二個坑：Apple Silicon Mac 直連 Maskrom 卡住

既然 U-Boot Loader 鎖死了讀取，正確途徑是透過 `rkdeveloptool rd 3` 讓晶片重置進入 **BootROM Maskrom 模式**，再以 `rkdeveloptool db` 載入只駐留於 RAM 的獨立 Loader（不修改 eMMC 任何資料）。

然而在 Apple Silicon Mac **直連 USB-C 埠**執行 `rkdeveloptool rd 3` 後，`rkdeveloptool ld` 完全找不到裝置；用 `ioreg` 檢查才發現：

```text
+-o IOUSBHostDevice@00100000  <class IOUSBHostDevice, !registered, !matched, active>
      "idProduct" = 13578  (0x350a)
      "idVendor"  = 8711   (0x2207)
```

這是 Apple Silicon USB-C 控制器直連 Rockchip BootROM 的常見列舉失敗（`!registered, !matched`）。

> 💡 **解法**：改透過外接 **USB 2.0 Hub**（或 USB-A 轉 USB-C 線接在 Hub 上）連接 momoBOOK，Mac 立即正常辨識並註冊：
> `DevNo=1  Vid=0x2207,Pid=0x350a,LocationID=103  Maskrom`

---

## 製作 RAM-only 無讀取限制的 RK3566 Loader

### 1. 下載 Rockchip 官方 `rkbin` 元件

從官方 [rockchip-linux/rkbin](https://github.com/rockchip-linux/rkbin) 的 `RKBOOT/RK3566MINIALL.ini` 可知 RK3566 所需的 471／472 元件為：
- **471 (DDR Init)**：`bin/rk35/rk3566_ddr_1056MHz_v1.26.bin`
- **472 (UsbPlug)**：`bin/rk35/rk356x_usbplug_v1.17.bin`

### 2. 修補 `rk356x_usbplug_v1.17.bin` 的讀取限制

先把未修補的官方 `rk356x_usbplug_v1.17.bin` 打包透過 `rkdeveloptool db` 載入 Maskrom，確認這台機器**未燒死 Secure Boot OTP**（`Downloading bootloader succeeded.`）；但執行 `rkdeveloptool rcb` 發現官方 `usbplug` 預設仍開啟 `Read Secure Mode: enabled`，讀 `0x44000` 依然回傳 `0xCC`。

反組譯 `rk356x_usbplug_v1.17.bin`（AArch64，檔頭僅有 `RSAK` 魔術字、無 RSA 簽章驗證）後，在 `0xa0a4` 與 `0xa1a4` 找到兩處比對讀取上限並跳轉填 `0xCC` 的條件分支：

- `0xa0a4`：`54000242`（`b.hs 0xa0ec`，預讀區塊上限檢查）
- `0xa1a4`：`54000b82`（`b.hs 0xa314`，主讀取上限檢查）

將這兩個位置的指令替換為 AArch64 `NOP`（`1f 20 03 d5`），再以 Python 依 `RKBOOT` 格式（`ucRc4Flag = 1` 關閉 RC4、`emSupportChip = 0x33353638`、加上 Rockchip 自訂 `CRC_32` 校驗碼）打包成 `rk356x_loader_unrestricted.bin`，並以 `rkdeveloptool unpack` 驗證格式完全正確。

---

## 實戰擷取與雙重校驗 `boot_b.img`

在裝置進入 Maskrom（透過 USB 2.0 Hub 連接）後執行：

```bash
# 1. 若剛測試過其他 loader，先重置回 BootROM Maskrom
rkdeveloptool rd 3
sleep 3
rkdeveloptool ld   # 確認為 Maskrom

# 2. 載入 RAM-only 無讀取限制版 Loader（不會寫入 eMMC）
rkdeveloptool db loader/rk356x_loader_unrestricted.bin
sleep 2

# 3. 驗證 boot_b 檔頭是否為 ANDROID!
rkdeveloptool rl 0x44000 8 /tmp/rktest/test_bootb.bin
# 實測輸出：414e44524f494421... ('ANDROID!')

# 4. 完整備份關鍵分區並做兩次讀取比對
rkdeveloptool rl 0x44000 196608 backups/boot_b.img
rkdeveloptool rl 0x13800 2048   backups/vbmeta_b.img
rkdeveloptool rl 0x14000 196608 backups/boot_a.img
rkdeveloptool rl 0x13000 2048   backups/vbmeta_a.img
rkdeveloptool rl 0x11000 8192   backups/dtbo_b.img
rkdeveloptool rl 0x0D000 8192   backups/misc.img

# 雙重讀取驗證 USB 傳輸零誤差
rkdeveloptool rl 0x44000 196608 /tmp/rktest/boot_b_verify.img
shasum -a 256 backups/boot_b.img /tmp/rktest/boot_b_verify.img

# 5. 重開機回 Android
rkdeveloptool rd
```

實測兩次讀取的 `boot_b.img` SHA-256 完全一致（`0753d12a21c5c5d3cde81dadb2fc4cfaaef5a609e2a4c3038995d97ae8451e62`），`vbmeta_a` 與 `vbmeta_b` 也確認為 `AVB0` `flags = 2`（已停用 AVB 驗證）。

> 👉 **下一步**：拿到原廠 `boot_b.img` 後，請見 **[[03 植入 Magisk v31.1 與解開系統封鎖]]**。
