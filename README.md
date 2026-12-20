# Photo Duplicate Utility

A free Windows desktop application that finds duplicate photos on your computer, external drives, and network shares — and lets you review them side by side. Part of the **Frog Utilities** family from Holistic Data: local-first, private, no subscription, no account.

## What it does

- Scans the folders you choose (recursively, with a per-folder option to turn that off), including local drives, external/USB drives, and network shares (UNC paths and mapped drives).
- Finds **exact** duplicates using content hashing (SHA-256) — never just filename or size guessing.
- Reads embedded photo metadata where present: dimensions, capture date, camera, exposure, GPS.
- Lets you compare duplicate photos side by side, with zoom and full metadata.
- Exports your photo inventory or duplicate list to a CSV file.

## What it does not do

**This version is read-only.** It never deletes, moves, renames, or otherwise modifies your photos. It only scans, compares, and reports — it is a duplicate *finder*, not an automatic cleanup tool. Safe duplicate management (reviewing and moving redundant copies, with safeguards) is planned for a future release.

There is no AI, no cloud upload, and no telemetry. All scanning and comparison happens entirely on your computer.

## Installing

1. Download the latest `PhotoDuplicateUtility-vX.Y.Z-win64.zip` from the [Releases](../../releases) page.
2. Extract it anywhere.
3. Run `photoduplicateutility.exe`. (Windows may show a SmartScreen warning because this build isn't code-signed — click "More info" → "Run anyway" if you trust the source.)

Requires Windows 10/11 and the Microsoft Edge WebView2 Runtime, which is already installed on most current Windows systems.

## Privacy

Everything this application does happens locally. It makes no outbound network connection on its own, with one exception: an explicit, user-initiated "Check for Updates" button, which checks this GitHub repository's latest release.

## License

Proprietary freeware — free to download and run, source not published. See [LICENSE](LICENSE) and [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).

## Support

If you find this useful, consider supporting development on [Ko-fi](https://ko-fi.com/holisticdataprojects).
