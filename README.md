# VendMatch for Windows

Download VendMatch, create your own workspace, and import your vendor or customer data.
This repository distributes client installers and instructions. The development
repository and its history remain separate.

## Choose your Windows edition — 2026.12.13.1

| Edition | Interface | Installer |
| --- | --- | --- |
| Desktop | The same web interface as Browser, inside a maximized Windows window | [Desktop Setup](https://github.com/vyaapak/VendMatch-Downloads/releases/download/v2026.12.13.1/VendMatch-AI-Desktop-Setup.exe) |
| Browser | Opens in your web browser | [Browser Setup](https://github.com/vyaapak/VendMatch-Downloads/releases/download/v2026.12.13.1/VendMatch-AI-Browser-Setup.exe) |
| Native | Separate Windows controls | [Native Setup](https://github.com/vyaapak/VendMatch-Downloads/releases/download/v2026.12.13.1/VendMatch-Native-Windows-Setup.exe) |

Desktop and Browser share one interface, application folder and data. Choose one
installer; either can open the shared local workspace. Native installs separately.
All three contain the latest import, DuckDB, review paging, evidence and older-batch
preparation improvements. Close the running application before updating.

Desktop now starts without a console key prompt. The first administrator can set
the API key on screen, exactly as in Browser, or cancel and use matching/review.
WebView2 Runtime is required by Desktop; setup checks for it.

## Native Windows pilot — 2026.12.13.1

[Download Native Windows Setup](https://github.com/vyaapak/VendMatch-Downloads/releases/download/v2026.12.13.1/VendMatch-Native-Windows-Setup.exe)

[Release notes and downloads](https://github.com/vyaapak/VendMatch-Downloads/releases/tag/v2026.12.13.1)
· [Getting started](https://github.com/vyaapak/VendMatch-Downloads/releases/download/v2026.12.13.1/GETTING_STARTED_NATIVE.txt)
· [SHA-256 checksums](https://github.com/vyaapak/VendMatch-Downloads/releases/download/v2026.12.13.1/SHA256SUMS.txt)

**New: quicker preparation of older batches.** The same 247,668-case FIN batch
prepared its review index in 14.4 seconds versus 55.5 seconds previously on the
test laptop (about 74% less waiting). A small, bounded group of local workers
shares the preparation; the complete index is published together. Existing
prepared batches open normally without rebuilding. Performance depends on the
laptop. Original evidence and review decisions stay unchanged.

**New: faster review screens in all three editions.** Case Analysis and Review loads
50 cases at a time. Evidence windows load only the selected pair; review history
loads when expanded. Search, status and duplicate-pattern filters work together,
and exports include all matching cases. Existing batches prepare a small review
index on first use, so their first opening after an update can take longer.
New imports prepare that index before the batch is published. Matching rules,
source evidence, users and saved decisions are preserved. Update in the same
edition folder after closing VendMatch; no reset or reimport is required.

**New: faster complete imports in all three editions.** The importer reuses prepared
source rows, name forms and company-level evidence instead of repeating the work
for every candidate pair. Name candidates expand one identity at a time to reduce
memory use. All rows are processed; this is not a sample-only duplicate check.
Formula caches and original source bytes are preserved. Matching thresholds,
evidence and review fingerprints stay the same. Existing data, saved profiles,
decisions and API settings survive updates. Close VendMatch, back up app/data and
update in the same edition folder; reimport to use the faster pipeline.

**New: DuckDB analysis in all three editions.** Source-data queries used by Chat Agent
and Open imported data now run on DuckDB analysis files. DuckDB also groups the
normalized keys used to identify duplicate candidates. SQLite retains accounts,
passwords, saved mappings, review cases/decisions and the original source snapshots
for recovery. There is no new database account or configuration step.

New imports prepare analysis before the complete batch appears. Older retained
batches prepare an analysis file on first use, which can take longer. A missing or
damaged-header analysis file is rebuilt from its retained source copy. Updates
preserve data and decisions; back up the entire app/data folder. Reimport to
regenerate candidates. English phonetic/shared-word rules and human review remain.
Grouping/totals benefit most; every lookup or full import is not guaranteed faster.

**New: fast preview and staged import in Native and Browser.** Upload a CSV or
Excel file once, review its headers and up to 50 sample rows, then confirm or
revise the mapping. Saved structures work with either format when headers match.
Full-file validation and matching run after confirmation, with progress and a
Cancel import button. A failed or cancelled import publishes no partial batch.
All source columns and original file contents are retained on success. Preview
statistics describe only the sample. Large Excel files can still take time to
process completely. This release uses the hybrid analysis backend described above.

**New: optional Site IDs and shared customer/vendor identity matching.** Repeated
rows with the same ID are grouped as one identity, retaining all contact, address
and company rows. Blank or unmapped Site IDs do not block import, and an identity
is not flagged against itself. JDE annotated headers such as Address Number
[F03012] and Alpha Name [F0101] receive mapping suggestions. Review them and choose
Vendor data or Customer data. Person/contact lists can use Customer data with ID
and name mapped.

**Address line 1 is a supported matching field again.** Usable normalized line-1
agreement can flag a candidate, even when suites/line 2 differ. Shared premises
require human review. NULL/dash/blank placeholders do not match. Individual Tax ID
is also supported separately from business Tax ID. Existing phone, email/domain
and name matching continues, with no automatic merging or identity decisions.

**For existing profiles/batches:** choose **Revise Mapping** to map Address line 1
and appropriate Tax ID fields, then reimport to apply the new policy. Older batches
and review history are retained; changed policy may require fresh review. All source
rows participate, including dated address records. Existing group/large-file limits
remain. Close VendMatch, back up app/data and update in the same edition folder.

**Also included: clearer batch archiving and import-profile removal in both editions.**
These shared actions remain **administrator-only**. In **Data batches**, select
**Archive batch** (Browser: **Archive**) to remove a dataset from review choices
while retaining its data, decisions and history. Archived batches stay visible
by default and can be restored. Native now refreshes review choices immediately
and clears cached cases/paging when no active batches remain.

In **Import Profiles**, select a structure and **Remove from import list** (Browser:
use its profile-card button). After both confirmations, it leaves current and future
import choices. Its database record/mapping and existing imported batches/decisions
are retained. This hides the shared profile for everyone in the organization;
it is not permanent deletion. Existing batches still show their saved mapping.

**Also included: maximized Native workspace and password help in both editions.** Native
opens maximized after sign-in and can be restored/minimized with the Windows
controls. **Forgot password?** on sign-in explains reviewer/admin options.
Administrators can reset reviewers through **Manage users → select user → Reset
password**. The first installation administrator can recover their own account
using the private code in `app/data/resolution_password_recovery.txt` (actual name
shown in help), accessible through the edition's **Open data folder** shortcut.
Supply that code, the original administrator email and a new password. Existing
sessions are revoked, and the code is single-use; restart VendMatch afterward to
create a new code for future recovery. Keep the code private. No reset email is
sent, and an email address alone cannot reset an account.

**Also included: ordinary CSV imports and reusable file structures.**
Choose **Import data file → New file structure** (or **New CSV structure**), select
your CSV, choose Vendor data or Customer data, map ID/name and optional fields,
then save and import. Next time, select the saved profile and **Use this structure**.
CSV and Excel can share a structure when column names and order match. Different
layouts prompt for a revised/new mapping. All source columns and original CSV
bytes are retained. Leading-zero IDs remain text; comma/semicolon/tab/pipe files
and UTF-8, BOM-marked UTF-16 or Windows-1252 text are supported. Files need headers
and data; the 100 MB upload and existing analysis/performance limits apply.

Install into your existing edition's folder after closing VendMatch and backing
up `app/data`. There is no need to uninstall or reset accounts/data/history/keys.

**Also included: Similar sounding names** flags English phonetic matches
(such as Smith/Smyth), or more than 50% shared meaningful words in **each** name.
Common legal endings are ignored; exactly 50% is insufficient. Evidence shows the
original names and matching source rows. The new flag works with case filters,
pattern counts and CSV export for both vendor and customer data. No AI key is
needed for this matching rule. Candidates still require human review.

**Reimport your source file to apply the new name rule to existing data.** Installing
alone does not recalculate saved batches. Previous batches and review history are
retained; the changed matching policy may require a new review after reimport.
Very large common-name groups are held back from name search, with a notice.

**Also included:**

- Native **Data quality**: completeness, uniqueness, supported-format summaries,
  searchable field results and workbook assessment using the existing mapping.
- Select **Vendor data** or **Customer data** when creating/revising an Excel import
  profile. The choice stays with the profile and batch. The same matching rules
  apply, with customer labels and CSV headers for customer datasets.
- Vendor/customer decision memory is separate even if IDs and source names match.
  Existing profiles and batches remain vendor data; source values are unchanged.

**Updating an existing native installation:** close VendMatch, back up the complete
`app/data` folder, then install into the same VendMatch Native folder. Accounts,
batches, decisions and saved keys are retained. You do not need to reimport a batch
that already has a quality scan. For customer data previously imported as vendors,
create/revise a customer profile and import it as a new customer batch.

Windows 10/11 x64 with .NET Framework 4.8 is required. Python is included.
The native interface uses Windows controls; it does not need WebView2 or an
embedded browser. This is an **unsigned pilot**; follow your company's security
policy for unknown-publisher prompts.

1. Run Setup for your Windows user, then open **VendMatch Native** from Start.
2. On first run, use the local setup-token file identified on the sign-in screen
   to create your own first administrator. The Start-menu **Open data folder**
   shortcut opens its location. Organization code is `default`.
3. Import your own workbook with **Import data file**, choose Vendor data or Customer data in a new
   file structure, map the fields and continue.
4. For hosted chat, the **first installation administrator** opens **Chat Agent →
   Set API key**. Enter your own funded OpenAI project key. It is saved locally in
   `app/data/.env` and reused after restart. **Change API key** replaces it later.
   Other users can use chat but cannot change the shared installation key.

## Create the first administrator

The client creates their own account; there is no default administrator password.

1. Start **VendMatch Native** after a fresh installation. The sign-in window
   automatically shows the initial setup fields and a **Create administrator** button.
2. Open **Start → VendMatch Native → Open data folder**. Open the setup-token
   text file whose name is shown on the sign-in screen. Its default location is
   `%LOCALAPPDATA%\Programs\VendMatch Native\app\data`.
3. Copy the token into **Local setup token**. Enter **Organization name**, **Your
   display name**, **Email**, and your chosen **Password** (12–128 characters).
   Leave **Organization code** as `default`.
4. Click **Create administrator**. This creates the first installation
   administrator and signs them in. The setup token is single-use; it cannot
   create another first administrator. Later launches show the normal sign-in form.

## Add other users

1. While signed in as the administrator, click **Manage users** at the top right.
2. On the **Users** tab, click **Create user**.
3. Enter the user's **Email**, **Display name**, **Role**, and **Initial password**
   (12–128 characters), then click **Save**. Repeat for each person.
4. Give each person their email, initial password and organization code (`default`
   for this organization). Share the password through an appropriate private channel.
5. They sign in to this same installation with their own account. Under
   **My account**, they can change their password. The administrator can also
   change roles, enable/disable users and reset passwords in **Manage users**.

Available roles are **Organization administrator**, **Primary reviewer**,
**Specialist reviewer**, and **Read-only**. Additional organization administrators
can manage users, but only the first installation administrator can change the
shared API key.

These accounts belong to this local installation. Installing VendMatch separately
on another laptop creates a separate workspace; accounts and data do not
synchronize automatically.

A fresh installation contains **no vendor files, accounts, history or API key**.
Default folder: `%LOCALAPPDATA%\Programs\VendMatch Native`.
This version installs separately from the previous Desktop/Browser edition and
does not automatically migrate that edition's workspace. Each laptop has its own
local data. Close other native copies before launching another.

The saved key is plaintext in the local data folder; keep that folder private.
Hosted chat requires internet access; OpenAI API charges are separate. Questions
and selected evidence are sent to OpenAI. Conversations are private to the
signed-in user. AI answers and duplicate candidates require human review; no web
research is enabled.

Before updating, close VendMatch and back up the complete `app/data` folder.
Install updates for the same Windows user into the same folder. Updates and
uninstall retain data, accounts and the saved key. Reinstalling there reuses them.

The installer is tested using only its own bundled modules. Checks cover quality
scans, customer imports and CSVs, case paging/search, history, exports, source
comparison, users, saved keys, simulated chat, real localhost backend requests,
fresh installation and update data retention. Name-rule tests also cover strict
thresholds, source-row evidence, customer mode, filters and exports.
Tests run on the development Windows system. Validate on a client laptop before
broad rollout. Large-import memory/performance limits remain, including some
100,000-row imports; this release does not claim to resolve all large-file crashes.

## Updated browser installer — 2026.12.13.1

[Download Browser Setup](https://github.com/vyaapak/VendMatch-Downloads/releases/download/v2026.12.13.1/VendMatch-AI-Browser-Setup.exe)
· [Browser getting started](https://github.com/vyaapak/VendMatch-Downloads/releases/download/v2026.12.13.1/GETTING_STARTED_BROWSER.txt)

This browser update automatically opens Set API key after the first installation
administrator signs in when no key is configured. It does not rely on a console
prompt. Saved keys are reused; Change API key replaces them. Other reviewers ask
the first administrator to configure the shared connection. No data reset is needed.

The browser installer also includes the Vendor data / Customer data selector and
customer terminology. Data quality remains available. It runs locally on the laptop,
not as a hosted website. It uses the earlier `%LOCALAPPDATA%\Programs\VendMatch AI`
installation folder and port 8766; the native installer has its own separate folder.
To update a browser installation, close it and run the Browser installer into its
existing folder. Data and saved keys are retained. There is no automatic migration
between native and browser workspaces.

## Earlier browser and embedded-browser desktop pilot

The earlier **2026.12.1.1** release remains available unchanged:

| Edition | Download |
| --- | --- |
| Earlier Desktop | [Desktop Setup](https://github.com/vyaapak/VendMatch-Downloads/releases/download/v2026.12.1.1/VendMatch-AI-Desktop-Setup.exe) |
| Earlier Browser | [Browser Setup](https://github.com/vyaapak/VendMatch-Downloads/releases/download/v2026.12.1.1/VendMatch-AI-Browser-Setup.exe) |

[Earlier release and setup instructions](https://github.com/vyaapak/VendMatch-Downloads/releases/tag/v2026.12.1.1).
The web-based Desktop uses WebView2. The Browser edition runs a service on the
client laptop, rather than deploying an internet-hosted website. The new native
release does not update those older installers.

Third-party software retains its included license notices.
