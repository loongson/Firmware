# Loongson UEFI Firmware Binaries for the Community (V5.0.0731-stable202611)

## 1. Overview

This release focuses on key component updates, boot management, filesystems, platform support, security, and system management. It also updates parameters for chip-specific PCIe PHY and controller logic, the IPMI protocol implementation for BMC communication, the Ext2/3/4 filesystem driver (EfiFs), and the Option ROM emulator (MultiArchUefiPkg).

This update covers Loongson 3A6000, 2K3000/3B6000M, 3B6000, 3C6000/S, 3C6000/D, and 3C6000/Q processors, as well as the accompanying 7A2000 bridge chip.

> [!NOTE]
> **About V5.0.0732-stable202611**
>
> Increased memory consumption during Option ROM emulation for multiple devices may trigger a memory allocation alignment issue in EDK II. To address this issue, the firmware for TD622E0 and TD622Z0 incorporates a workaround based on V5.0.0731-stable202611, bumping the version to V5.0.0732-stable202611. All other changes remain the same as in V5.0.0731-stable202611.

## 2. Key Component Updates

This table summarizes changes relevant to community users. It omits detailed versions and implementation details for selected silicon initialization, hardware management, and platform components.

| Component | Updated Version | Changes |
|---|---|---|
| Loongson-FwSdk | V5.0.0731-stable202611 | Updated platform initialization, firmware volume layout, boot management, firmware updates, and board support. |
| EDK II (public code) | edk2-stable202608 | Added LoongArch64 stack protection and the new GPT partition library. Improved exception handling, trusted computing support, and firmware update compatibility. |
| PCIe basic module | - | Improved PCIe resource management and read/write ordering to resolve data errors and timeouts in specific scenarios. |
| IPMI support modules | - | Added a BMC communication toggle in firmware setup, revised the IPv6 configuration page, and fixed account management and dual-port configuration issues. |
| Ext2/Ext3/Ext4 filesystem driver | EfiFs v1.13 | Updated the codebase to GRUB 2.16, adding disk caching and support for 64-bit timestamps. |
| EmulatorDxe | V1.2 | Enabled the event callback wrapper on LoongArch64. Improved event initialization and resource cleanup when image loading fails. |

## 3. Support for Chips and Platforms

### 3.1 2K3000/3B6000M Platforms

- Disabled hardware page table walking (HPTW) on 2K3000CA to match other chip revisions;
- Improved AVS, memory controller, and PCIe low-power settings;
- Capped the PCIe Maximum Read Request Size (MRRS) at 4096 bytes to optimize PCIe performance;
- Optimized PCIe initialization routines;
- Corrected SATA PHY reset handling so affected hard drives can establish a link;
- Improved the robustness of firmware updates on some platforms.

### 3.2 3A6000 Platforms

- Fixed a cache coherency issue between the Security Engine (SE) and the processor;
- Adjusted the voltage and frequency mappings for selected models.

### 3.3 3B6000/3C6000 Platforms

- Optimized initialization of the LCL processor interconnect and PCIe on multi-node platforms to improve boot stability;
- Improved PCIe device initialization and DMA transfer stability to resolve device timeouts and data inconsistencies in specific configurations;
- Added a PCIe MultiDev option in firmware setup for multi-node systems to adjust the maximum number of SR-IOV virtual functions (VFs) for specific devices;
- Fixed configuration space access for affected SR-IOV virtual functions on multi-node systems. This resolves timeouts when enabling certain virtual functions on Mellanox ConnectX-6 Lx adapters;
- Hid inapplicable 7A PCIe slot settings in firmware setup.

### 3.4 7A Series Bridge Chips

- Improved USB wake reliability during the transition to S3 on the 7A2000;
- Added support for both 32-bit and 64-bit PCIe memory spaces during early display initialization on the 7A2000.

### 3.5 Motherboards and Peripherals

- Reduced the risk of accidentally overwriting memory SPD data on misconfigured XB6MXC0 boards;
- Worked around an intermittent reboot failure with release builds on the AC612A0 running Loongnix Server 23.3 with a BMC card installed.

## 4. General Features and Improvements

### 4.1 New Features

- Added support for detecting multiple operating systems on the same disk's EFI System Partition (ESP). The firmware will now create a boot entry with the full loader path for each system and display it as "OS name (disk description)";
- Improved boot entry names for RAID and SAS disks;
- Added separate controls for IPv4 and IPv6 HTTP Boot;
- Added initial support for UEFI Capsule updates. Capsule and conventional updates share the same progress screen;
- Added a choice of screenshot destination. Press `Ctrl+F7` in firmware setup to select a device and view the save status, volume label, path, filename, and file size in the current interface language;
- Added a NumLock indicator setting, enabled by default;
- Added a PCIe device details page and support for reporting physical slot numbers through SMBIOS on supported boards;
- Added SMBIOS Type 41 records for onboard devices such as graphics, network, SATA, and NVMe controllers, including their PCI information;
- Added Loongson-specific OEM SMBIOS Type 236 records so that BMC modules can read the board's southbridge information;
- Added support for notifying the BMC module when POST completes.

### 4.2 Optimizations and Adjustments

- Updated the Ext2/Ext3/Ext4 driver (EfiFs) to v1.13, based on GRUB 2.16. This version adds disk caching to improve read performance and supports 64-bit timestamps;
- Disabled the ISO 9660 filesystem driver by default. System images must use the standard EFI boot layout described in Section 6. This change resolves boot failures with Debian and other installation images under the default settings;
- Disabled automatic registration of the built-in UEFI Shell boot entry when Secure Boot is enabled, in line with EDK II behavior;
- Improved error handling and diagnostics for TPM startup, self-tests, and PCR synchronization;
- Updated the BMC account policy to reject weak passwords when users set or change a password in the management interface;
- Moved IPv6 options to a subpage of BMC network settings and disabled BMC IPv6 networking by default;
- Allowed each platform to independently enable or disable the BMC communication interface;
- Set the default early display resolution to 1024 × 768;
- Moved the AC power recovery policy to the Power Management menu. The firmware applies this policy when entering S4 or S5 to determine what happens when power returns;
- Compressed the SMC firmware and boot logo data in firmware volumes to redistribute space between PEI and DXE in desktop and server images;
- Reduced the firmware space and memory used by PCI device and vendor information;
- Removed POST code log entries of little diagnostic value;
- Changed the firmware vendor identifier in the EFI System Table to `LOONGSON`. The identifier appears in the Linux boot log.

## 5. General Bugfixes

### 5.1 Security and System Management

- **Fixed CVE-2026-97631**;
- Improved random number services during early boot;
- Fixed unexpected warm reboots that could occur when enabling features such as TPM support;
- Fixed IPv6 configuration issues on dual-port BMC modules and improved error handling when the IPMI interface is disabled;
- Corrected the DVFS flag when only BMC temperature monitoring is enabled so the operating system no longer reports frequency scaling as enabled in this case.

### 5.2 Boot and Firmware Updates

- Improved error handling to prevent the system from hanging if firmware volume information cannot be read;
- Fixed an unexpected reboot that could occur when pressing Enter during Fast Boot;
- Fixed an issue where the device DMA did not stop working under certain circumstances when Memtest86+ was started, resulting in memory verification errors;
- Fixed an issue that could cause `spi -u` and the firmware update interface to load the wrong firmware image when multiple filesystems were present;
- Fixed an issue that left an empty file after a firmware backup was canceled.

### 5.3 Display and Firmware Setup

- Fixed missing or late boot logos in some configurations;
- Fixed loss of the console output mode after a reboot;
- Fixed an issue that prevented `F9` from restoring defaults on other setup pages;
- Fixed an issue that disabled Above 4G when restoring defaults on desktop platforms;
- Fixed layout issues in the Option ROM setup screens of some RAID controllers and network adapters;
- Corrected how the PCIe information page displays the prefetchable attribute of I/O BARs and the base address of the 64-bit prefetchable memory window. The page will now display the vendor or device ID when a device name is missing and truncate long names.

### 5.4 SMBIOS and Hardware Information

- Fixed an issue that prevented the first update to the SMBIOS Type 1 system UUID from taking effect;
- Improved system stability during online updates to SMBIOS strings;
- Corrected the distinction between DIMM and SO-DIMM modules in SMBIOS Type 17 records;
- Corrected the memory transfer rate unit to MT/s. Firmware setup displays the bus frequency separately in MHz.

## 6. Notes

> [!WARNING]
> This firmware requires **at least 8 MB of SPI flash**. Booting from 4 MB SPI flash is no longer supported.

- **PXE security update.** Users who boot over IPv4 or IPv6 PXE should update promptly to address CVE-2026-97631;
- **Boot media compatibility.** The ISO 9660 filesystem driver is disabled by default. Place the EFI bootloader according to the type of media;
  - **Hard drives and USB drives.** Place the bootloader on the EFI System Partition (ESP), using `\EFI\BOOT\BOOTLOONGARCH64.EFI` as the default path for LoongArch64 removable media and treating directory and file names as case-insensitive on FAT filesystems;
  - **Optical disc images.** Embed a FAT-formatted EFI boot image in the ISO, place the bootloader at the path above inside that image, and add an EFI entry pointing to it in the El Torito boot catalog, since placing an `.efi` file in a regular ISO 9660 directory alone is insufficient for this boot method.
- **Mainline Linux DVFS driver support**
  - **Current release (stable202611).** Support for the mainline Linux DVFS driver remains a community preview. Firmware images that support this driver carry the `_mainline-dvfs` suffix in their filenames (e.g., `[...]_mainline-dvfs.fd`), but the firmware version shown in BIOS setup does not include `_mainline-dvfs`;
  - **Next release (stable202702).** Support for the mainline Linux DVFS driver will become official and will be enabled by default. To accommodate older kernels on 2K3000 series platforms, we plan to add an option in BIOS setup to switch between DVFS modes;
- **Video memory settings for the 2K3000 series.** In response to community requests, we have completed development of a BIOS setup option for adjusting the amount of video memory on 2K3000 series platforms. This option will be available in the next release, stable202702;
- **SMBIOS storage.** Persistent SMBIOS data now uses the V1 structure. Account for this change when updating the UUID, manufacturer, or other board information online;
- **Screenshots.** The destination device must contain a `ScreenShot.flag` marker file and have at least 50 MB of free space. The firmware saves screenshots in the device’s root directory as `YYYYMMDDHHMMSS.bmp`.

## 7. References

- English release notes for 202608 (V5.0.0639-stable202608) <https://github.com/loongson/Firmware/blob/main/docs/changelist_V5.0.0639-stable202608-EN.md>
- EDK II baseline (edk2-stable202608 release notes) <https://github.com/tianocore/edk2/releases/tag/edk2-stable202608>
- EDK II PXE driver security advisory (CVE-2026-97631) <https://github.com/tianocore/edk2/security/advisories/GHSA-99cj-7hg9-mp4m>
- EDK II CLANGDWARF support for LoongArch64 <https://github.com/tianocore/edk2/pull/12515>
- EDK II stack protection for LoongArch64 <https://github.com/tianocore/edk2/pull/12677>
- EDK II discussion of Secure Boot and the built-in UEFI Shell <https://github.com/tianocore/edk2/issues/10471>
- EDK II memory allocation alignment issue and proposed fix <https://github.com/tianocore/edk2/pull/13564>
- EfiFs v1.13 release notes <https://github.com/pbatard/EfiFs/releases/tag/v1.13>
- EmulatorDxe V1.2 event callback wrapper on LoongArch64 <https://github.com/kilaterlee/MultiArchUefiPkg/pull/2>
- UEFI Specification 2.11 §13.3.2.1 (ISO-9660 and El Torito) <https://uefi.org/specs/UEFI/2.11/13_Protocols_Media_Access.html#iso-9660-and-el-torito>
