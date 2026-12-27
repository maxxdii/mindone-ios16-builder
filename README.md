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

## Verified development artifacts (2026-12-27 UTC)

- [Kernel, symbols, receipt and licenses](../../actions/runs/52041331167/artifacts/17948558673), run 52041331167, success. Kernel is 17,262,192 bytes, plain ARM64 subtype 0, SHA-256 `0626046aac5944898889e80a7f83bd19a0da4a4146d5cc5472ce675d57bb192d`. All 114 applied patches include the 22 MindOne board patches.
- [Minimal RAM init and boot-core objects](../../actions/runs/52041331167/artifacts/17947718498), same run.
- [ARM64 VivaMTLDriver development bundle and corresponding source](../../actions/runs/52041337175/artifacts/17948791194), run 52041337175, success. Driver is 14,931,920 bytes; SHA-256 `963feed04478873973e812dd2699fffe5ee11ccd099a87e83594e5fa3a895682`. Host/mock and Valhall descriptor checks passed, not tested on actual hardware.
- [Independent ZIP/receipt verification and QEMU run](../../actions/runs/52044610315), started. QEMU is only an emulated generic ARM64 boot smoke test and does not validate MindOne's actual display, USB, storage, touch, cellular or GPU.

Artifacts expire on 2027-01-01 UTC. Do not flash these development components.

### Exact-artifact verification update

All three downloaded ZIPs passed independent SHA-256, binary hash, Mach-O header/type, and receipt/provenance checks on Ubuntu. [Verification evidence](../../actions/runs/52044610315/artifacts/17949542361).

After supplying Ubuntu's missing iPXE emulator ROM dependency, the exact built kernel and minimal init produced the PID 1 banner and heartbeat on both Cortex-A55 and Cortex-A76 QEMU CPU models. The strict upstream framebuffer snapshot decoder nevertheless returned `incomplete_decode` (three unknown glyphs on each model); neither test is labeled PASS. No panic marker was observed in the decoded snapshot. [Receipt and logs](../../actions/runs/52047610973/artifacts/17950734564). [Further diagnostics](../../actions/runs/52048096284) are collecting serial text and framebuffer images without altering the kernel or relaxing the decoder gate.

### 65-second QEMU follow-up and stopping point

[Run 52048096284 evidence](../../actions/runs/52048096284/artifacts/17951062089): the exact same kernel and minimal init reached PID 1 on both emulated CPU models. Each decoded framebuffer shows 12 heartbeat occurrences and no panic marker. Cortex-A76 passed the unchanged strict upstream gate (zero unknown glyphs, exit 0). Cortex-A55 remained incomplete (three unknown glyphs in one network-initialization log line, exit 3). The serial output was empty; the framebuffer snapshot is not a complete boot trace. The overall matrix remains non-passing.

**Real-device installation remains blocked.** No validated MindOne chainloader, device-specific reserved-memory/framebuffer inputs, stock Android restoration image, or local full iOS filesystem is available. The documented root filesystem preparation also requires local macOS disk-image/filesystem tooling. Do not substitute another phone's bootloader or use the QEMU ADT on hardware.

**Development security limits:** the evaluated upstream kernel logs report permissive sandbox and integrity-policy stand-ins, static battery fallback, and an unlocked/no-passcode keystore. These are development bring-up components, not the security properties of a production iPhone. Do not use the experimental OS for personal accounts, sensitive data or daily cellular communication.
