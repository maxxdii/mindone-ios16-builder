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
