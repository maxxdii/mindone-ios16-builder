# MindOne iOS 16 kernel builder

This independent GitHub Actions workflow compiles the ARM64 development kernel for the iKKO MindOne from the [XNU MindOne port](https://github.com/iasnezhkov/xnu-mindone/tree/774d41742afde2bcc0f6ed4069673a59c31d627a/ios16). It selects the `mindone-wave2` patch set for the device.

## Build

Open [Actions](../../actions/workflows/mindone.yml) and select **Run workflow** on `main`. The job also runs when the workflow file changes on that branch. It uses a standard GitHub-hosted macOS runner with a 45-minute limit.

The runner fetches a fixed public source revision, checks the upstream manifest and dependency hashes, runs the upstream tests, builds the startup components and compiles XNU. It checks for 22 device patches and a plain ARM64 kernel before saving the final artifact.

## Outputs

- **mindone-init-and-core** contains a minimal test executable, object files and build receipts.
- **mindone-xnu-arm64** contains the development kernel, build receipt, upstream revision and SHA-256 checksum.

Build artifacts expire after five days. See the upstream [license](https://github.com/iasnezhkov/xnu-mindone/blob/774d41742afde2bcc0f6ed4069673a59c31d627a/ios16/LICENSE) and [third-party notices](https://github.com/iasnezhkov/xnu-mindone/blob/774d41742afde2bcc0f6ed4069673a59c31d627a/ios16/NOTICE).

**Do not flash these files.** The artifacts omit the boot image, chainloader, proprietary firmware and iOS filesystem. Compilation does not establish that the phone can boot, make calls, send messages or use mobile data. The workflow takes no device inputs or repository secrets.

## Build reconciliation and separate GPU workflow

The first two macOS runs (52035393465 and 52036034523) completed the startup components and toolchain but failed applying board patch 02 to `bsd/kern/bsd_init.c`. The pinned XNU base lacks the early UFS probe block expected by the upstream patch. The kernel workflow now checks the original patch SHA-256, adjusts only that stale hunk to introduce both required probe calls, and checks the corrected SHA-256. A Linux source-only patch preflight reproduced the failure and confirmed all 22 MindOne patches plus the same upstream patches apply (114 applied in total). This is not a compiled-kernel or hardware result.

The [separate GPU workflow](../../actions/workflows/gpu.yml) builds the pinned userspace Metal/Panfrost bundle, runs host/mock validation, checks the ARM64 output and includes corresponding open source and licensing notices. Third-party graphics assets excluded by the upstream build are also excluded from the source export. The GPU workflow does not access device data or build a boot image.

## Remaining installation prerequisites

A development kernel alone cannot boot this phone. The upstream port requires a compatible ARM64 chainloader accepting the SWEETXNU payload, device-specific reserved-memory and framebuffer information to generate the device tree, and a local, lawfully obtained iPhone10,3 iOS 16.7.16 (20H392) IPSW for the documented root filesystem recipe. Wi-Fi firmware is a separate local device input. None of these private/proprietary inputs are uploaded here. A known-good Android recovery and partition/slot restoration procedure are required before attempting any real device installation.
