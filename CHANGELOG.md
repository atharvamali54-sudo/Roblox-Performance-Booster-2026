# Changelog

All notable changes to **RbxTool** will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com), and this project adheres to Semantic Versioning.

---

## [1.1] - 2026-12-23
### Added
- **Multi-Instance Session Manager:** Added ability to launch and manage multiple Roblox client windows simultaneously on a single PC.
- **Visual FastFlags Editor:** Introduced a built-in UI for switching graphics backends (DirectX 11, DirectX 10, Vulkan) and tweaking rendering flags without editing `ClientAppSettings.json` manually.
- **Custom Client Themes:** Added support for dark/light UI themes and local configuration profile storage.
- **One-Click State Rollback:** Added automatic backup creation before applying tweaks, allowing instant restoration via the **Restore Defaults** button.

### Improved
- Refined the **Adaptive Frame Pacing** algorithm to reduce micro-stutters on 144Hz+ displays.
- Reduced background memory footprint of the utility by ~35%.
- Updated compatibility checks for the latest December 2026 Roblox client builds.

### Fixed
- Fixed an issue where the shader cache cleaner skipped certain temporary folders on Windows 11 24H2+.
- Resolved minor UI scaling glitches on high-DPI laptop screens.

---

## [1.0.2] - 2026-11-18
### Improved
- Enhanced **Competitive (Max FPS)** preset to better optimize integrated Intel UHD and AMD Radeon Vega graphics.
- Faster detection of custom Roblox installation directories.

### Fixed
- Fixed a rare crash when applying presets while Roblox Player was already running in the background.
- Corrected a typo in the system requirements status check.

---

## [1.0.0] - 2026-10-30
### Added
- Initial public release of **RbxTool** for Windows 10 and Windows 11 (64-bit).
- Core **FPS Unlocker** engine using safe, zero-injection client configuration methods.
- Three built-in optimization profiles: *Competitive*, *Balanced*, and *Quality / Studio*.
- Basic temporary log and texture cache cleaner.
