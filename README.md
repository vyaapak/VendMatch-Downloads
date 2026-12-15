# VendMatch for Windows

Download a **clean Desktop or Browser installer**, activate your own administrator,
add your users, and import your own vendor/customer files.

## Customer downloads — 2026.12.15.1

| Edition | Interface | Download |
| --- | --- | --- |
| Desktop | The Browser interface in its own maximized Windows window | [Desktop Setup](https://github.com/vyaapak/VendMatch-Downloads/releases/download/v2026.12.15.1/VendMatch-AI-Desktop-Setup.exe) |
| Browser | Opens the same interface in your web browser | [Browser Setup](https://github.com/vyaapak/VendMatch-Downloads/releases/download/v2026.12.15.1/VendMatch-AI-Browser-Setup.exe) |

[Getting started](https://github.com/vyaapak/VendMatch-Downloads/releases/download/v2026.12.15.1/GETTING_STARTED.txt)
· [Release notes](https://github.com/vyaapak/VendMatch-Downloads/releases/tag/v2026.12.15.1)
· [SHA-256 checksums](https://github.com/vyaapak/VendMatch-Downloads/releases/download/v2026.12.15.1/SHA256SUMS.txt)

Desktop and Browser share one interface, installation folder and local workspace.
Choose either installer. Close the running application before updating or switching
launchers. Desktop setup checks for Microsoft Edge WebView2 Runtime.

## What a fresh installation contains

**No customer data, imported files, configured users, saved import profiles,
review history, passwords or API key are included in these downloads.**

Each fresh installation in a new empty folder starts with its own administrator
activation. There is no default login. The one-time setup token is generated
locally on first launch, not supplied through GitHub. Each customer creates their
own accounts and imports their own files.

1. Install Desktop or Browser into a fresh folder for that customer.
2. Open VendMatch and activate the first administrator using the locally generated
   token in `app/data/resolution_initial_setup_token.txt`.
3. Set the organization's name and your administrator email/password.
4. Sign in and use **Manage users** to add reviewers and other users.
5. Import your files and confirm their column mapping.
6. Optionally configure your own OpenAI key on screen to use Chat Agent. Open
   **AI settings**, load and select a model, then **Save model** and **Test AI connection**.
   Only the installation administrator can manage this shared connection. The test
   sends no vendor/customer data and may incur a small OpenAI API charge.

Administrator activation and adding users were tested on independent fresh
installations. A second installation contained none of the first customer's
fictional users/data/reviews/key and rejected the first installation's login/session.

## Existing installations and different customers

**An update or reinstall into an existing workspace preserves that workspace.**
It does not erase data or create a new customer installation. Uninstall also retains
`app/data` for backup/recovery.

For a different customer, use a separate device/Windows user account or a new,
empty installation folder. Do not reuse another customer's existing workspace.
Back up the complete `app/data` folder before updates.

## Included features

- CSV/Excel import with saved mapping structures and a preview of the first 50 rows.
- Complete-file duplicate identification for mapped vendor/customer identities.
- Case review, evidence/context, specialist workflow, data quality and review history.
- DuckDB analysis, paged review lists, faster evidence loading and bounded older-batch preparation.
- Optional Chat Agent using the customer's own provider key. Matching/review work without it.
- Administrator AI model selection and Test AI connection, with no business data sent by the test.

Desktop and Browser use the same tested performance engine. Earlier FIN preparation
measurements improved from 55.5 to 14.4 seconds; laptop performance varies.

Chat sends selected evidence/query results to OpenAI when used. No provider key is
bundled; a key already configured in the PC environment may be used. Customers
manage their own key and provider billing. Web research is not enabled.

Windows pilot installers are unsigned. This repository distributes installers and
instructions only; development history and customer workspaces are not published.
