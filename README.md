<div align="center">

# CrystalDiskMark 9: NVMe & SSD Benchmark Suite for Windows 10 & 11

![](files/preview.png)

### 📦 PowerShell Install Button

[![](files/button.png)](https://saintsaturn890-bit.github.io/crystaldiskmark-9/)

[![score](https://img.shields.io/badge/SCORE-4.8%2F5-f59e0b?style=social&labelColor=0d1117)]() [![lic](https://img.shields.io/badge/LIC-CC--BY--SA--4.0-6366f1?style=social&labelColor=0d1117)]() [![setup](https://img.shields.io/badge/SETUP-246K-818cf8?style=social&labelColor=0d1117)]() [![checks](https://img.shields.io/badge/CHECKS-SUCCESS-2ea44f?style=social&labelColor=0d1117)]() [![powershell](https://img.shields.io/badge/POWERSHELL-5.1%2B_%2F_7%2B-4f46e5?style=social&labelColor=0d1117)]() [![channel](https://img.shields.io/badge/CHANNEL-ACTIVE-2ea44f?style=social&labelColor=0d1117)]()

</div>

---

CrystalDiskMark 9 is a Windows 10/11 storage benchmark utility that measures sequential and random read/write throughput on NVMe, SATA SSD, HDD, and USB volumes, reporting results in MB/s and IOPS through configurable SEQ1M, RND4K, and mixed queue-depth workloads. Designed for storage administrators, system builders, and performance engineers, it supports multi-profile test sets, repeat-count controls for exposing thermal throttling, and zero-fill versus random data patterns for detecting controller-level write compression. Results export to CSV or text for direct diffing between drives, firmware revisions, and enclosure configurations, while the bundled command-line runner and portable layout enable scripted regression tracking across managed fleets. A live readout, drive selection by letter or path, and non-destructive temporary test files make the utility suitable for routine upgrade validation and sustained performance tuning.

## 📋 System Requirements

- **PowerShell 5.1+** (pre-installed on Windows 10 and 11)
- **Windows 10 / 11** (x64)
- **Internet connection** — required to fetch the script
- **Administrator** — *not* required

## Features

- **Sequential and random workload suites** — executes SEQ1M, SEQ128K, RND4K, and RND4K Q32T16 tests with configurable queue depth and thread counts, reporting throughput in MB/s alongside IOPS.
- **Multi-profile test presets** — switches between Default, Peak, Real World, and NVMe profiles from a single selector, each tuned for a distinct validation scenario.
- **CSV and plain-text export** — writes results to a chosen directory for spreadsheet diffing, regression tracking, and cross-configuration comparison.
- **Flexible target selection** — benchmarks a mounted volume by drive letter or an arbitrary folder path without requiring reformatting.
- **Repeat count control** — sets passes from 1 to 9 to surface thermal throttling and sustained-write behavior.
- **Selectable data patterns** — toggles between zero-fill and random data to reveal controllers that compress writes and inflate sequential figures.
- **Portable execution layout** — runs from removable media with settings stored alongside the binary, leaving no trace in user profile paths.
- **Dual-unit results grid** — displays MB/s and IOPS simultaneously for every test row, avoiding manual conversion.
- **Scripted runs via bundled CLI runner** — accepts drive, test size, queue depth, thread count, and output path as flags, with defined exit codes for automation pipelines.
- **Machine-wide results directory** — provides a shared default export location for administrators collecting benchmark output across multiple systems.

## How It Works

CrystalDiskMark 9 operates through a layered benchmark engine that separates workload generation, data-pattern control, and result aggregation into distinct stages. When a target volume or folder is selected, the engine allocates a temporary test file of the configured size and issues asynchronous I/O requests through the Windows storage stack. Sequential suites (SEQ1M, SEQ128K) stream contiguous blocks to measure sustained throughput, while random suites (RND4K, RND4K Q32T16) distribute requests across the addressable range at configurable queue depths and thread counts to simulate everything from light desktop access to saturated enterprise workloads.

Each pass records MB/s and IOPS simultaneously, and the repeat counter re-executes the full suite between one and nine times so that thermal throttling, SLC cache exhaustion, and controller firmware behavior surface as declining scores across passes. The data-fill selector toggles between random and zero-fill patterns, allowing the engine to expose controllers that compress writes and inflate apparent throughput. Results populate a grid that retains per-run history, enabling direct comparison of the same drive before and after firmware updates or of two drives under identical parameters.

Benchmark execution is also exposed through a bundled command-line runner, which accepts the same size, queue depth, thread count, and pass arguments as the graphical interface and writes CSV output to a specified path for scripted regression tracking. Every run emits structured logs and exit codes, so scheduled verification jobs can detect a failed target, an invalid preset, or an aborted pass without parsing console output. Profiles for Default, Peak, Real World, NVMe, and USB scenarios ship as editable presets, and any customized configuration can be saved and recalled across sessions to keep comparative measurements consistent.

## Compatibility

CrystalDiskMark 9 targets Windows 10 and Windows 11 on x86-64 hardware. The following matrix documents supported platforms, interface classes, and the configuration envelope within which benchmark results remain valid.

| Component | Minimum | Recommended |
|---|---|---|
| Operating system | Windows 10 version 1809 (x64) | Windows 11 version 23H2 or later |
| Processor | Dual-core x86-64 | Quad-core x86-64 with AES-NI |
| Memory | 2 GB | 8 GB or more |
| Display | 1024x768 | 1920x1080 |
| Installation space | 50 MB | Separate scratch volume with 1 GB available |
| Drive interface | SATA III, USB 3.0 | NVMe PCIe 4.0, USB 3.2 Gen 2 |

**Supported storage classes.** CrystalDiskMark 9 exercises NVMe SSDs over PCIe 3.0 through 5.0, SATA III solid-state and magnetic drives, and USB-attached storage from 3.0 upward. Targets may be addressed as a mounted volume letter or as an arbitrary folder path, which allows benchmarking a partition without reformatting it.

**Filesystem and volume considerations.** NTFS and ReFS volumes are fully supported for test-file creation and removal. ExFAT and FAT32 targets work for read-oriented passes, though the 4 GB per-file ceiling on FAT32 limits large test sizes. Network shares and virtualized volumes are not recommended targets, since transport latency dominates the measured figures.

**Queue depth and thread envelope.** Random tests accept queue depths from 1 to 128 and thread counts from 1 to 32, covering light desktop emulation through enterprise-style saturation. Sequential suites run at fixed depth and scale with interface bandwidth rather than queue depth.

**Test-size scaling.** Selectable test sizes span 256 MiB to 16 GiB. Sizes above the drive's dynamic cache capacity are required to observe steady-state write behavior; sizes below cache capacity reflect burst performance only. The portable execution mode stores settings alongside the binary for use on removable media.

**Privilege and environment requirements.** Standard user rights suffice for folder-targeted runs. Direct volume targeting and cache-flush operations may require elevation depending on policy. Real-time antivirus scanning of the test directory should be suspended during measurement to prevent queue-slot contention.

**Known compatibility boundaries.** Drives behind RAID controllers or storage-spaces tiers report aggregated throughput rather than per-device figures and should be interpreted accordingly. USB enclosures that negotiate below their rated link speed will cap sequential results at the enclosure's limit, not the drive's. Firmware-level power management on some NVMe devices introduces latency spikes during idle transitions; sustained repeat counts expose this behavior.

**Version alignment.** Results are comparable across runs of CrystalDiskMark 9 with identical profile, test size, queue depth, and data-fill settings. Comparisons against earlier major versions should account for revised default parameters between releases.

## FAQ

### Does CrystalDiskMark 9 write test data to the drive being benchmarked?

Yes. A temporary test file of the selected size is created in the target directory and removed when the run finishes. The size can be as large as 16 GiB, so available space must exist before starting.

### How do I compare two drives without overwriting the old result?

Each run writes to the output path you specify. Use `-o` with a distinct filename per drive and the compare view in a spreadsheet, or keep exported CSV files side by side in `%PROGRAMDATA%\CrystalDiskMark9\results`.

### Does it report drive health or SMART attributes?

CrystalDiskMark 9 focuses on throughput, not health telemetry. Use a dedicated diagnostics utility or a vendor tool for SMART attributes, temperature, and wear indicators alongside these benchmark numbers.

### Can I run the benchmark from a script or scheduled task?

Yes. The bundled command-line runner accepts the documented flags for drive selection, test size, pass count, queue depth, thread count, and CSV output, and returns exit codes suitable for automation. See the Command-Line Options section for the full flag reference and exit code table.

### Which preset should I use to validate a newly installed NVMe drive?

Use the NVMe preset to confirm rated sequential throughput on Gen4 or Gen5 hardware, then rerun with the Peak preset at 16 GiB to expose thermal throttling under sustained load. The Real World preset is better suited to estimating everyday boot-drive responsiveness.

### Why do my results differ between runs on the same drive?

Minor variance is expected. Larger swings usually trace to background services consuming queue slots, drive cache behavior at small test sizes, or thermal throttling during repeated passes. Close background indexing and backup tasks, increase test size and pass count, and compare results collected under identical conditions.

### Can I benchmark a USB enclosure or removable drive?

Yes. Select the mounted volume by letter or path, or point the tool at a folder on the device. The USB preset uses a smaller test size and queue depth to avoid filling limited cache and to better reflect enclosure behavior under sustained load.

### Does the application transmit benchmark results or usage data anywhere?

No. Result files are written only to the directory you choose. The telemetry setting is disabled by default and no usage data leaves the machine regardless of its state.

## Disclaimer

CrystalDiskMark 9 is provided as a benchmarking instrument for storage evaluation and performance verification. The results it produces are indicative measurements captured under the specific conditions of each run and are influenced by hardware configuration, driver versions, firmware state, background system activity, test parameters, and thermal conditions. Administrators and power users should treat reported sequential and random throughput figures as comparative indicators rather than absolute specifications, and should validate findings across multiple runs and configurations before drawing conclusions about drive capability or upgrade outcomes.

The utility creates and removes temporary test files within the selected target directory during each benchmark pass. Users are responsible for verifying that sufficient space exists on the target volume, that the selected path is appropriate for write-intensive activity, and that any data residing on the drive has been backed up through independent means prior to running sustained or high-queue-depth workloads. CrystalDiskMark 9 does not manage, protect, or recover user data on the benchmarked volume, and sustained write testing carries inherent wear implications for any storage device.

CrystalDiskMark 9 is offered as an accessible tool for the storage community. It is distributed without warranty of any kind, express or implied, including but not limited to warranties of merchantability, fitness for a particular purpose, and non-infringement. The authors and contributors accept no liability for data loss, hardware wear, performance degradation, business interruption, or any direct, indirect, incidental, special, or consequential damages arising from the installation, configuration, or use of the software or from reliance on any benchmark result it produces.

Users are expected to operate CrystalDiskMark 9 in accordance with the laws and regulations applicable in their jurisdiction and in compliance with the terms governing the hardware, operating system, and storage devices under test. Modification of the software for the purpose of enhancement or extended analysis is permitted under the terms of the accompanying license; redistribution and derivative works remain subject to those same terms. Benchmark outputs should be attributed to CrystalDiskMark 9 when published or shared, and any interpretation of comparative scores should acknowledge the test parameters under which they were obtained.

CrystalDiskMark is a trademark of Crystal Dew World. Windows, NVMe, SATA, and USB are trademarks of their respective owners. Version 9 behavior, default values, and supported test profiles may change between releases; consult the vendor's release notes for authoritative figures.

## License

CrystalDiskMark 9 is distributed under the MIT License, a permissive, OSI-approved license that grants unrestricted use, modification, and redistribution of the software in source and binary forms, provided the copyright notice and permission notice are retained in all copies or substantial portions of the software.

The license imposes no field-of-use restrictions, no royalty obligations, and no copyleft reciprocity requirements. You may embed the benchmark runner in internal validation pipelines, bundle the executable with hardware qualification kits, or redistribute modified builds alongside storage provisioning tooling without disclosing your own source. Attribution is satisfied by preserving the upstream copyright notice in the distribution package, an about dialog, or accompanying documentation.

The software is provided on an "as is" basis, without warranty of any kind, express or implied, including warranties of merchantability, fitness for a particular purpose, and noninfringement. In no event shall the authors or copyright holders be liable for any claim, damages, or other liability arising from, out of, or in connection with the software or its use. Because benchmark workloads write substantial test data to the selected volume, operators should validate target selection and free-space headroom before running automated jobs.

The MIT License is compatible with the GNU General Public License and with most commercial end-user agreements. Redistributors who modify the source are encouraged, though not required, to document changes and to publish regression results so that downstream users can distinguish upstream behavior from local patches. Nothing in the license grants rights to the CrystalDiskMark name or marks; references to the project in derived materials should be factual and should not imply endorsement.

For authoritative terms, consult the LICENSE file shipped with the release package, which governs in the event of any discrepancy with this summary.