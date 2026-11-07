# StorageInventory

**Find out what's taking up space on your Windows PC.**

StorageInventory scans a drive or folder and shows you where the space is going. See your largest files and folders, explore the results, and save a detailed list for later.

It's read-only, so your files stay exactly where they are.

![StorageInventory results screen](docs/images/results.png)

**[Download StorageInventory](https://github.com/eunni-dotcom/StorageInventory/releases/latest)** · Windows 10 and 11 (64-bit) · Free and open source

## What can it do?

- **Find the space hogs.** See your largest files and folders, plus a breakdown by file type.
- **Keep a record.** Save file and folder lists as CSV reports, with an optional Excel workbook.
- **Scan safely.** StorageInventory reads file and folder information without opening, moving, changing or deleting your files.
- **See what was missed.** If a folder couldn't be accessed, the app tells you rather than treating the scan as complete.

## Getting started

1. **Download** `StorageInventory.exe` from the [latest release](https://github.com/eunni-dotcom/StorageInventory/releases/latest).
2. **Open** the app. There's nothing to install, and you don't need administrator access.
3. **Choose** the drive or folder to scan, then pick a separate location to save your reports. The reports folder must be outside the location you're scanning.
4. **Start the scan.** When it finishes, review the results in the app or open the exported reports.

You can cancel a scan at any time.

> **Windows security notice:** The app isn't code-signed, so Windows SmartScreen may display a warning. Download it from the official Releases page and check the SHA-256 checksum in the release notes before deciding whether to run it.

## Your reports

A finished scan creates three CSV reports:

| Report | What's inside |
| --- | --- |
| **Files** | File names, locations, sizes and dates. |
| **Folders** | Folder sizes, contents and totals. |
| **ScanErrors** | Folders or files the scan couldn't fully read, including skipped links. |

You can also choose to create an **Excel workbook (.xlsx)**. Excel doesn't need to be installed to generate it.

Reports are saved to the folder you choose. StorageInventory doesn't upload them or collect usage data. Because reports include file names and paths, review them before sharing.

## Good to know

StorageInventory helps you understand your storage; it doesn't clean up or delete files. Reported sizes are based on file information and may differ from the space actually used on disk. If a scan can't read everything, its results will say so.

## More information

[Roadmap](docs/roadmap.md) · [Build from source](docs/release.md) · [Contributing](CONTRIBUTING.md) · [Report a security issue](SECURITY.md)

Licensed under the [MIT License](LICENSE).
