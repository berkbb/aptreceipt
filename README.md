<img src="aptreceipt/Assets.xcassets/Logo.imageset/aparment_macos-2@256.png" width="160" alt="Apartment Receipt Logo" />

# AptReceipt

A modern, native macOS application to effortlessly generate, manage, and export official apartment income and expense receipts.

## Features

- **GitHub Release Update Checker:** Integrated automatic and manual update checker querying GitHub Releases API with semantic version evaluation and 1-click downloads.
- **Multi-Country Late Payment Compensation Engine:** Master toggle switch with dedicated country profiles supporting Turkey (🇹🇷 KMK Md. 20/c statutory 5%), Romania (🇷🇴 Law 196/2018 Art. 77 up to 0.2%/day with 30-day grace period), International (🌐 HOA Bylaws), and Custom (⚙️) settings. Late months follow the due day and grace period (every started month after the grace period counts), and money is calculated in decimal with half-up rounding to cents.
- **Official A4 Invoice Format:** Styled to official ISO A4 itemized invoice standards with dual issuer/payer cards, service breakdown table, statutory tax exemption clause, dynamic country legal citations, and amounts in words.
- **Vector PDF & JPEG Export:** Export crystal-clear vector PDF documents with selectable text or high-resolution JPEG images.
- **Locale-Aware Smart Filenames:** Automatically generates descriptive filenames containing apartment name, document type, flat number, resident, and billing period formatted in the user's selected language.
- **Trilingual Support (English, Turkish, Romanian):** 1-to-1 localization for English (default), Turkish, and Romanian, automatically resolving to system locale or user choice.
- **Interactive License Viewer:** Direct read-only inspection of the GNU General Public License v3.0 from Preferences and About windows, highlighting publisher **Babadogan Tech and Edu**.
- **Real-Time Live Receipt Preview:** Live interactive preview card dynamically updates as you type.
- **Automatic Theme Support:** Light, Dark, and Automatic System appearance modes.
- **Dedicated Settings Window:** Accessible from the macOS Menu Bar (`Cmd+,` / `Preferences`) or the compact gear icon on the main screen. Toolbar tabs for Building, Residents, Vendors, Appearance, Signature, Backup and About, each laid out as grouped native sections. Edits on all tabs form one draft that **Save & Close** validates and commits and **Cancel** discards. Settings → About also offers **Reset Settings…**, which restores language, theme, currency, late-fee configuration and the launch update check while keeping all building data, residents, vendors, receipts, logo and signature.
- **Several Buildings:** Switch, add or delete buildings from the building menu in the main window's header. Each building keeps its own settings, residents, vendors, services, late-fee settings, receipt number and archive; language, theme and the verification key are shared. Existing data stays the first building.
- **Residents Directory:** Save flat numbers and resident names for one-click auto-fill.
- **Digital Signature:** Import authorized signature images (PNG/JPEG) to print directly onto exported receipts.
- **Auto-Incrementing Sequence Numbers:** Receipt numbers increment automatically after generation.
- **Financial Report & Cash Register Balance (Kasa Özeti):** Monthly income-expense balance sheet, net cash balance KPIs, expense breakdown by category with proportional progress meters, and transaction ledger.
- **Dues Tracking Checklist & WhatsApp Reminders:** Interactive resident payment ledger showing who paid and who is pending for any period, with 1-click WhatsApp payment reminders.
- **A4 Printable Apartment Bulletin Board Notice (Pano İlanı):** Generates and exports official A4 PDF notice sheets ready to hang on building bulletin boards or share on resident groups.
- **Batch Dues Generator (Toplu Aidat Makbuzu):** 1-click generation of sequential receipts for all or selected apartment flats in a single operation.
- **Offline QR Receipt Verification:** Each receipt's QR code holds only a code sealed with this installation's key (ChaCha20-Poly1305): a phone camera shows it and offers to copy it, and no personal detail is readable, even if it is searched. Residents send the copied code to the management. **File → Verify Receipt…** (or the Receipt Archive) opens a photo, PDF or the pasted code on this Mac and shows the receipt as a POS-style slip stamped Genuine, Not Verified or Older Receipt, together with how it compares with the archive. No server or web page is involved; the key stays on this Mac and travels with *Export Full System Backup*, so keep backup files private, and Settings → Backup shows it as a recovery code to write down and restore on another Mac (restoring asks for confirmation first). Older receipts without a code cannot be verified, but their details are still compared with the archive.
- **Apple Vision & PDFKit Invoice OCR Import:** Smart OCR text and amount recognition from scanned vendor invoices or PDFs, with automated page-2 attachment merging into exported receipt PDFs.

---

## UI Screenshots

<table>
<tr>
  <td align="center"><b>Main Dashboard (English - Dark Mode)</b></td>
  <td align="center"><b>Main Dashboard (Romanian - Dark Mode)</b></td>
</tr>
<tr>
  <td><img src="docs/screenshots/05_main_dashboard_en.png" width="480" alt="Main Dashboard English" /></td>
  <td><img src="docs/screenshots/06_main_dashboard_ro.png" width="480" alt="Main Dashboard Romanian" /></td>
</tr>
<tr>
  <td align="center"><b>Management Expense Dashboard</b></td>
  <td align="center"><b>Financial Report & Cash Balance (Kasa Özeti)</b></td>
</tr>
<tr>
  <td><img src="docs/screenshots/08_management_expense_dashboard.png" width="480" alt="Management Expense Dashboard" /></td>
  <td><img src="docs/screenshots/12_financial_report.png" width="480" alt="Financial Report & Cash Balance" /></td>
</tr>
<tr>
  <td align="center"><b>Preferences (Multi-Country Late Fee & Building)</b></td>
  <td align="center"><b>Vendors & Expense Services Directory</b></td>
</tr>
<tr>
  <td><img src="docs/screenshots/03_settings_view.png" width="480" alt="Preferences & Late Fee Settings" /></td>
  <td><img src="docs/screenshots/09_settings_vendors.png" width="480" alt="Vendors and Services Settings" /></td>
</tr>
<tr>
  <td align="center"><b>Dedicated About Window (with Update Checker)</b></td>
  <td align="center"><b>Receipt Archive & History</b></td>
</tr>
<tr>
  <td><img src="docs/screenshots/07_about_window.png" width="480" alt="About Window with GitHub Updates" /></td>
  <td><img src="docs/screenshots/11_receipt_archive.png" width="480" alt="Receipt Archive and History" /></td>
</tr>
<tr>
  <td align="center"><b>Batch Dues Receipt Generator</b></td>
  <td align="center"><b>Printable A4 Bulletin Board Notice (Pano İlanı)</b></td>
</tr>
<tr>
  <td><img src="docs/screenshots/13_batch_dues.png" width="480" alt="Batch Dues Receipt Generator" /></td>
  <td><img src="docs/screenshots/14_bulletin_board_notice.png" width="480" alt="Bulletin Board Notice" /></td>
</tr>
<tr>
  <td align="center"><b>Official A4 Income Receipt (PDF / JPEG)</b></td>
  <td align="center"><b>Official A4 Expense Receipt (PDF / JPEG)</b></td>
</tr>
<tr>
  <td><img src="docs/screenshots/02_receipt_document.png" width="480" alt="Income Receipt Certificate" /></td>
  <td><img src="docs/screenshots/04_receipt_outcome.png" width="480" alt="Expense Receipt Certificate" /></td>
</tr>
<tr>
  <td align="center" colspan="2"><b>Verify Receipt (Offline QR Check)</b></td>
</tr>
<tr>
  <td align="center" colspan="2"><img src="docs/screenshots/15_verify_receipt.png" width="720" alt="Verify Receipt window with a POS-style receipt slip" /></td>
</tr>
</table>

---

## Requirements

- macOS 13.0 (Ventura) or later
- Apple Silicon (`arm64`) Mac

---

## Installation

1. Download `aptreceipt-<version>.dmg` from the [latest release](https://github.com/berkbb/aptreceipt/releases/latest).
2. Open the DMG and drag **aptreceipt** into **Applications**.
3. Launch the app (see the Gatekeeper note below on first launch).

### Gatekeeper & Quarantine

AptReceipt is **ad-hoc signed** and **not notarized** by Apple. When a file is downloaded from the internet, macOS adds a `com.apple.quarantine` attribute to it, and Gatekeeper blocks quarantined apps that are not notarized. On first launch you will see a warning such as *"aptreceipt" cannot be opened because Apple cannot check it for malicious software*.

Allow the app in one of these ways:

- **macOS 15 (Sequoia) or later:** Try to open the app once, then go to **System Settings → Privacy & Security**, scroll down and click **Open Anyway** next to the aptreceipt message, and confirm.
- **macOS 13–14:** Right-click (or Control-click) the app in **Applications**, choose **Open**, then click **Open** in the dialog.
- **Terminal (any version):** Remove the quarantine attribute:

  ```bash
  xattr -dr com.apple.quarantine /Applications/aptreceipt.app
  ```

On newer macOS versions Gatekeeper may also refuse to open the downloaded **DMG** itself. Allow it the same way in **Privacy & Security**, or run `xattr -d com.apple.quarantine ~/Downloads/aptreceipt-*.dmg` before opening it.

This is only needed once per downloaded version. Because every update is a new download, you may need to repeat it after installing an update.

### Verifying Downloads

Each release includes a `SHA256SUMS.txt` file. Download it next to the DMG and run:

```bash
shasum -a 256 -c SHA256SUMS.txt
```

### Updating

AptReceipt checks GitHub Releases for new versions (**Check for Updates…** in the app menu, Settings → About, or the About window). Settings → About shows the installed version, the result of the last check and, if you turn it on, checks at every launch; this option is off by default, so the app contacts GitHub only when you ask it to. When an update is available, **Download Update** saves the release DMG to your **Downloads** folder, verifies its SHA-256 checksum and Ed25519 signature, and opens it (if macOS blocks opening it, the app explains how to allow it). Quit AptReceipt, drag the new version onto **Applications** and choose **Replace**, then open it again (the Gatekeeper note above applies to each new version). If a release has no DMG attached, the release page opens in your browser instead.

---

## Releasing (Maintainers)

Release DMGs are signed with an Ed25519 key so the in-app updater only installs builds you published. The public key is embedded in `aptreceipt/Info.plist` (`AptReceiptUpdatePublicEDKey`); the private key lives in your login keychain.

- **First-time setup** (already done for this repository; only repeat if you are replacing the key, which also requires updating `AptReceiptUpdatePublicEDKey`):

  ```bash
  xcrun swift scripts/update_signing.swift generate .secrets/aptreceipt-update-signing-key.txt
  ```

- **On a new Mac**, restore the key from your backup copy:

  ```bash
  xcrun swift scripts/update_signing.swift import .secrets/aptreceipt-update-signing-key.txt
  ```

- **Publishing a release:** bump the version in Xcode, add the version's section to `CHANGELOG.md`, commit and push, then run `./release.sh`. It builds the app, creates the DMG and `SHA256SUMS.txt`, signs the DMG (`.dmg.sig`), and publishes all three to GitHub Releases.

Keep a copy of the private key somewhere safe outside the repository. If it is lost, existing installs cannot verify new updates and users must update manually from the release page.

---

## Security

To report a vulnerability, use GitHub's private reporting; see [SECURITY.md](SECURITY.md).

---

## License

This project is licensed under the **GNU General Public License v3.0 (GPL-3.0)** - see the [LICENSE](LICENSE) file for details.

Publisher: **Babadogan Tech and Edu**
