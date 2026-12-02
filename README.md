# pdx234 AviumUI 16.2.2 ReSukiSU + SUSFS Kernel

GitHub Actions cloud-built kernel for **Sony Xperia 1 V (`pdx234`)** running **AviumUI 16.2.2 / LineageOS 23.2 (Android 16 QPR2)**.

## Kernel & ROM Alignment

- **Upstream Kernel**: `LineageOS/android_kernel_sony_sm8550` @ `49d976a625bb87fbf9dde9dc0a9f46fd16bc3214` (`Linux 5.15.208`)
- **Defconfig**: `pdx234_defconfig` extracted directly from the built Stage 3 `boot.img` (`IKCONFIG`, matching `MODVERSIONS` + `LTO_CLANG_FULL`)
- **Boot Image Header**: Boot Header v4 (`os_version=16.0.0`, `patch_level=2026-09`, `0x200001a9`)
- **Features**: ReSukiSU / SukiSU-Ultra + SUSFS (`gki-android13-5.15`) + KPM + Baseband-guard + ZRAM LZ4 1.10.0 / LZ4KD + BBR

## How to Build & Flash

1. Open **Actions** → **Build pdx234 AviumUI 16.2.2 Kernel (ReSukiSU + SUSFS)** → **Run workflow**.
2. Download `boot-pdx234-avium16-resukisu-susfs.img` (or `AnyKernel3-pdx234-avium16-resukisu-susfs.zip`) and the matching Manager APK + `ksu_module_susfs` from the generated **Release**.
3. Flash via fastboot:
   ```bash
   fastboot flash boot boot-pdx234-avium16-resukisu-susfs.img
   fastboot reboot
   ```
   *(If anything fails to boot, flash back the stock `stage3/boot.img`.)*
