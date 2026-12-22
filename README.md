# Photo Duplicate Utility

A free desktop application for Windows and macOS that finds duplicate photos on your computer, external drives, and network shares — lets you review them side by side, and can safely move redundant copies out of the way. Part of the **Frog Utilities** family from Holistic Data: local-first, private, no subscription, no account.

## What it does

- Scans the folders you choose (recursively, with a per-folder option to turn that off), including local drives, external/USB drives, and network shares (UNC paths and mapped drives, on Windows and macOS alike).
- Finds **exact** duplicates using content hashing (SHA-256) — never just filename or size guessing.
- Reads embedded photo metadata where present: dimensions, capture date, camera, exposure, GPS.
- Lets you compare duplicate photos side by side, with zoom and full metadata.
- **Move Duplicates**: safely relocates redundant exact-duplicate copies to a folder you choose — all at once, as a hand-picked batch, or one photo at a time. One verified copy is always kept per group. Every file is copied, re-verified byte-for-byte, and only then removed from its original location. **Undo** restores everything, any time.
- **Suggested Photo Locations**: finds likely photo folders on your computer automatically (Pictures, cloud-sync folders, memory cards, external drives, and more). Nothing is scanned until you say so.
- A cloud-sync safety warning before moving files into or out of a folder synced by OneDrive, Google Drive, Dropbox, or iCloud.
- Exports your photo inventory, duplicate list, or a per-folder summary to a CSV file.

## What it does not do

**Never permanent deletion.** At most, a redundant copy is relocated to a folder you chose — and that move can always be undone. There is no AI, no cloud upload, and no telemetry. All scanning, comparison, and moving happens entirely on your computer.

## Screenshots

![Side-by-side comparison of two duplicate photos](screenshots/screenshot-1-compare.png)
![Duplicates list, with a Keeper badge and per-file move controls](screenshots/screenshot-2-duplicates-list.png)
![Move Duplicates dialog, showing destination, layout choice, and a live preview](screenshots/screenshot-3-move-duplicates.png)
![Move complete summary, with Open Destination Folder and Undo](screenshots/screenshot-4-move-complete.png)

All screenshots use synthetic demo photos — no real personal data.
More at [holisticdata.com/photo-duplicate-utility](https://holisticdata.com/photo-duplicate-utility/).

## Installing

### Windows

1. Download the latest `PhotoDuplicateUtility-vX.Y.Z-win64.zip` from the [Releases](../../releases) page.
2. Extract it anywhere.
3. Run `photoduplicateutility.exe`. (Windows may show a SmartScreen warning because this build isn't code-signed — click "More info" → "Run anyway" if you trust the source.)

Requires Windows 10/11 and the Microsoft Edge WebView2 Runtime, which is already installed on most current Windows systems.

### macOS (Public Preview — Apple Silicon and Intel)

1. Download the Apple Silicon or Intel `.zip` from the [Releases](../../releases) page (check your Mac's chip under **About This Mac**).
2. Unzip it and drag **Photo Duplicate Utility.app** into your **Applications** folder.
3. The first time you open it, macOS will say it "cannot be opened because it is from an unidentified developer." This is expected — this build is **ad-hoc signed, not notarized** (no paid Apple Developer account). Right-click (or Control-click) the app, choose **Open**, then confirm **Open**. You only need to do this once.

Requires macOS 11+. The Apple Silicon build is tested on real hardware. The Intel build is compiled and signed the same way but has not been runtime-verified on actual Intel Mac hardware — both are offered as a **Public Preview**; please report any issues.

## Privacy

Everything this application does happens locally. It makes no outbound network connection on its own, with one exception: an explicit, user-initiated "Check for Updates" button, which checks this GitHub repository's latest release.

## License

Proprietary freeware — free to download and run, source not published. See [LICENSE](LICENSE) and [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).

## Support

If you find this useful, consider supporting development on [Ko-fi](https://ko-fi.com/holisticdataprojects).
