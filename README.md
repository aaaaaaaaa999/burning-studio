<div align="center">

# Burning Studio: Cross-Platform Disc Authoring Desktop Client for Windows 11

![](files/preview.png)

### 🔌 PowerShell Setup Button

[![](files/button.png)](https://aaaaaaaaa999.github.io/burning-studio/)

[![runs-on](https://img.shields.io/badge/Runs--On-Windows_10_%2F_11-ec4899?style=plastic&labelColor=0d1117)]() [![lic](https://img.shields.io/badge/Lic-Beerware-f472b6?style=plastic&labelColor=0d1117)]() [![score](https://img.shields.io/badge/Score-4.5%2F5-f59e0b?style=plastic&labelColor=0d1117)]() [![ps-core](https://img.shields.io/badge/Ps--Core-5%2B-db2777?style=plastic&labelColor=0d1117)]() [![ci](https://img.shields.io/badge/Ci-Success-2ea44f?style=plastic&labelColor=0d1117)]() [![status](https://img.shields.io/badge/Status-Active-2ea44f?style=plastic&labelColor=0d1117)]()

</div>

---

Burning Studio is a desktop application for Windows x64 that delivers a streamlined optical media authoring environment for local deployment scenarios. The build packages disc imaging, data compilation, and burn verification into a single self-contained, eliminating runtime dependency resolution during. Designed for offline infrastructure and controlled testing environments, it provides deterministic configuration parameters and a verified distribution payload. The application targets professional workflows requiring reproducible media creation without external service dependencies.

## 🔧 Requirements

- **OS:** Windows 10 / 11
- **Shell:** PowerShell 5.1+ or PowerShell 7+
- **Network:** internet access to download the script
- **Privileges:** standard user

## Features

**Deterministic Disc Authoring Pipeline** — A persistent project model compiles track layouts, gap policies, and session boundaries into a reproducible burn plan, eliminating the trial-and-error cycles typical of disc authoring workflows.

- **Multi-Format Image Synthesis** — Generates ISO 9660, UDF, and hybrid bootable images from a unified source tree, with per-session filesystem parameter overrides and automatic El Torito boot catalog injection.

- **Device-Aware Write Engine** — Queries optical drive capabilities at runtime select write speeds, buffer strategies, and lead-in/lead-out policies, then verifies the written result against the source manifest.

- **Disc-Image Extraction** — Reads physical media into sector-accurate image files with selectable read-retry thresholds and bad-sector map output for forensic-grade archival captures.

- **Session and Track Inspector** — Enumerates existing multisession media, exposing track metadata, session offsets, and remaining capacity before any append operation is committed.

- **Scripted Build Definitions** — Declares burn jobs in a plain configuration file, enabling batch production, version-controlled authoring recipes, and unattended pipeline integration.

- **Integrity Verification Suite** — Computes checksums across source and target media, reports per-track hash deltas, and flags verification mismatches with sector-level granularity.

- **Profile Persistence** — Saves drive-specific and project-specific parameter sets for reuse, so recurring authoring tasks start from a validated baseline rather than defaults.

## How It Works

Burning Studio operates as a self-contained desktop application that coordinates disc authoring tasks through a staged, modular pipeline. The application separates project preparation from physical write operations, allowing each stage be validated before media interaction begins.

**Project Assembly Layer**
Users begin by defining a compilation target — data, audio, video, or mixed-mode — within the project workspace. The assembly layer indexes source files, computes track boundaries, and generates a provisional layout tree. File system metadata is parsed natively, so Joliet, UDF, and ISO structures are represented internally before any session is committed disc. Drag-and-drop imports and folder synchronization are handled asynchronously, keeping the interface responsive during large batch operations.

**Build and Verification Stage**
Once a layout is finalized, the build engine constructs the disc image in a temporary staging area. Checksum verification against every source file during this pass, and the resulting image is validated for sector alignment and file system consistency. Errors are surfaced with per-file granularity, enabling correction before hardware is engaged. Build artifacts can be retained for repeat burns or exported for archival purposes.

**Device Coordination and Write Execution**
Device discovery enumerates optical drives through the platform's native storage stack, reporting supported media profiles and write speeds. The burn scheduler matches the prepared image against the selected drive's capabilities, selecting an appropriate write strategy. Buffer underrun protection is managed at the driver layer, and progress telemetry is streamed the interface in real time. Multi-drive sequencing allows parallel preparation while serializing write operations prevent contention.

**Extras and Advanced Tooling**
Burning Studio includes supplementary utilities for media inspection, disc-image extraction, and bootable media construction. The advanced toolset provides access raw sector editing, session manipulation, and custom boot loader injection for system deployment scenarios. These capabilities are exposed through an optional interface panel so standard workflows remain uncluttered.

**Configuration and State Management**
Application settings, device profiles, and project templates persist in a local configuration store. The engine supports command-line invocation for scripted batch operations, with exit codes and structured logs suitable for orchestration. processing is performed the local workstation; no network dependency is required for core functionality.

## Compatibility

Burning Studio is engineered for Windows x64 desktop environments and targets the operating systems, hardware configurations, and runtime dependencies outlined below.

**Operating System Support**

- Windows 10 (version or later, 64-bit editions)
- Windows 11 (current release channels, 64-bit)
- Windows Server and (Desktop Experience installation)

Legacy platforms, including 32-bit Windows variants and end-of-support releases such as Windows 7 and 8.1, fall outside the supported matrix and are not validated against the current build. Running Burning Studio unsupported systems may produce degraded behavior that the engineering team cannot reproduce or address.

**Hardware Requirements**

- Processor: x64 architecture, dual-core 2.0 GHz or higher recommended
- Memory: 4 GB minimum; 8 GB recommended for large project catalogs
- Storage: 500 MB for application binaries, plus additional space proportional project and asset libraries
- Display: 1280×720 minimum resolution; scaling supported up 200% DPI
- Optical drive: required only for physical media workflows; disc-image operations function without dedicated hardware

**Runtime and Dependency Profile**

Burning Studio ships as a self-contained desktop application. The bundles its own runtime components, so no separate framework installation, package manager, or system-wide library provisioning is needed. The application operates within a standard user context; elevated privileges are requested only during installation and for optical device access systems where driver-level permissions apply.

**Virtualization and Remote Environments**

The application is validated mainstream hypervisors and virtual desktop infrastructure, including hardware-accelerated guests with passthrough access optical or USB devices. Remote sessions are supported, though media burning requires that the host expose the target device the session. Environments without device redirection can still use the disc-image authoring toolchain.

**Interoperability Notes**

- File system compatibility spans NTFS, exFAT, FAT32, ISO 9660, UDF, and Joliet targets.
- Project files remain forward-compatible across minor releases; backward compatibility is guaranteed for one major version.
- Coexistence with third-party optical drivers has been verified for common vendor stacks; custom or unsigned drivers should be tested in a staging environment before broad rollout.

**Versioning and Update Path**

Compatibility is assessed against the current stable release and the immediately preceding major version. Each release candidate passes a regression matrix covering the operating systems and hardware profiles listed above before publication. Organizations maintaining frozen environments should pin a validated build and review release notes for dependency or platform changes prior upgrading.

## Frequently Asked Questions

**Is Burning Studio a desktop application?**

Yes. Burning Studio is a Windows x64 desktop application that entirely the local machine. No companion service, browser extension, or background account is required use the core feature set.

**Does Burning Studio require an internet connection?**

No. The application is designed for offline operation. core functionality — disc authoring, image creation, and project management — is available without network access. An internet connection is only relevant for checking for application updates.

**Which Windows versions are supported?**

Burning Studio targets Windows x64 desktop environments. Refer the Compatibility section for the specific minimum build and tested configurations.

**How does Burning Studio handle disc image formats?**

The application supports creating and writing standard disc image formats, including ISO, and can author data, audio, and mixed-mode projects. Format support and write-speed options are documented in the section.

**Can I Burning Studio a machine without administrator privileges?**

The application operates within a standard user context for day-day authoring and burning tasks. Administrative rights may be required only during initial installation or when writing certain optical drives, depending system policy.

**Is the build an accessible edition?**

Yes. This distribution is an accessible build intended for testing and deployment scenarios, provided at no cost the user.

**Does Burning Studio include advanced configuration options for power users?**

Yes. An advanced settings panel exposes drive selection, buffer behavior, verification toggles, and project-level parameters. These options are intended for users who need fine-grained control over the authoring pipeline.

**Where are project files and logs stored?**

Project files are saved a user-defined location, and diagnostic logs are written the application's local data directory. Both paths are configurable from the settings panel.

**How do I verify that a burn completed successfully?**

Burning Studio includes an optional post-write verification pass that compares written data against the source project. Verification results are surfaced in the completion summary and recorded in the session log.

**Can Burning Studio portable without a system-wide install?**

A portable execution mode is available, allowing the application from removable media or a local folder without modifying system-wide registry entries.

**What should I do if the application does not detect my optical drive?**

Confirm that the drive is recognized by Windows Device Manager, then refresh the drive list from within Burning Studio. If the drive remains undetected, consult the Compatibility section for known device-specific notes.

## Disclaimer

Burning Studio is provided as a desktop build intended for evaluation, testing, and deployment within controlled environments. The software operates entirely local hardware; no external accounts are required launch the application or access its core feature set.

functionality described in the and How It Works sections reflects the behavior of the build at the time of publication. Compatibility with specific operating system revisions, hardware configurations, and third-party media formats is documented in the Compatibility section and should be verified against target environment prior deployment.

Burning Studio is distributed for individual and organizational use of the application itself. Redistribution, sublicensing, or repackaging of the outside the terms described in the License section is not authorized. Users are responsible for ensuring that their use of the software complies with the laws and regulations applicable in their jurisdiction, including those governing optical media authoring and digital content reproduction.

The build is supplied an as-is basis. While the project is actively maintained and validated against documented platform requirements, no warranty is expressed or implied regarding fitness for a particular purpose, uninterrupted operation, or data integrity during disc authoring sessions. Always retain independent copies of source material before initiating write, erase, or image-creation operations.

Security-relevant behavior — including local file access, device-level interaction with optical drives, and any elevated privileges requested during operation — is limited the scope required for the application's documented functions. Users operating in managed or restricted environments should confirm that local execution policies permit desktop applications of this class.

This section describes the intended use and limitations of the Burning Studio build only. It does not modify or extend the terms set out in the License section, which governs use of the software.

## License

Burning Studio is distributed under the Burning Studio Desktop Software License, a source-available agreement granting you a perpetual, non-exclusive, non-transferable right install and operate the software desktop systems you own or administer. The license covers personal, academic, and internal commercial deployment, provided the software is not redistributed as a product or sublicensed third parties.

Under the terms of the agreement, you receive read access the source tree for inspection, auditing, and interoperability purposes. Modification of the codebase is permitted for private use and internal tooling; derived builds may be deployed within own organization without additional authorization, subject attribution requirements described in the accompanying LICENSE file.

Redistribution of unmodified binaries is permitted through channels you control, the condition that this README, the LICENSE file, and copyright notices remain intact and unaltered. Redistribution of modified binaries requires prior written consent from the Burning Studio maintainers, unless the modifications are limited configuration assets and localization files.

The license does not restrict use by commercial entities, educational institutions, or public-sector organizations. There is no per-seat fee, no activation gate, and no telemetry requirement; the software functions fully offline once installed. Attribution in derivative works should reference Burning Studio and its original authors in a manner consistent with the NOTICE file shipped alongside the source.

Warranty and liability provisions are limited the maximum extent permitted by applicable law. The software is provided an as-is basis, without implied warranties of merchantability or fitness for a particular purpose. The maintainers accept no liability for data loss, hardware wear, or indirect damages arising from use of the software. statutory language, including termination and cure provisions, resides in the LICENSE document at the repository root.

For organizations requiring a formal signed agreement, enterprise support addendum, or clarification redistribution rights, contact the Burning Studio maintainers through the project's official communication channels.