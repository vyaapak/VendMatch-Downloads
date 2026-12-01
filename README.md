# VendMatch AI for Windows

Download VendMatch AI, create your own workspace, and import your vendor data.
This repository distributes installers and client instructions. The development
repository remains separate.

## Download

Choose **one** installer for Windows 10 or 11, 64-bit x64:

| Option | Download | Opens in |
| --- | --- | --- |
| Desktop | [Download Desktop Setup](https://github.com/vyaapak/VendMatch-Downloads/releases/download/v2026.12.1.1/VendMatch-AI-Desktop-Setup.exe) | A dedicated Windows application window |
| Browser | [Download Browser Setup](https://github.com/vyaapak/VendMatch-Downloads/releases/download/v2026.12.1.1/VendMatch-AI-Browser-Setup.exe) | Your default browser on this laptop |

[Release and all downloads](https://github.com/vyaapak/VendMatch-Downloads/releases/tag/v2026.12.1.1)
· [Getting started](https://github.com/vyaapak/VendMatch-Downloads/releases/download/v2026.12.1.1/GETTING_STARTED.txt)
· [SHA-256 checksums](https://github.com/vyaapak/VendMatch-Downloads/releases/download/v2026.12.1.1/SHA256SUMS.txt)

## Get started

1. Download and run your chosen Setup executable. Install for your Windows user.
2. Open **VendMatch AI Desktop** or **VendMatch AI Browser** from the Start menu.
3. Enter your own OpenAI project API key in the local prompt to enable hosted chat.
   Press Enter without a key to use matching and review without hosted chat.
4. Follow the first-run setup page. It identifies a local setup-token file; use that
   token to create your organization and first administrator.
5. Create reviewer accounts, then import your own vendor workbook.

Python is included. Desktop Setup offers to install Microsoft's WebView2 Runtime
if missing, which requires an internet connection. Your IT policies may require
administrator assistance for dependencies or security approval.

## Fresh workspace and local data

A fresh installation contains **no vendor data, accounts, API keys or decision history**.
Desktop and Browser are two interfaces to the same application and installation folder;
installing both does not create two separate datasets.

The browser option runs a local service on this laptop. It is not a hosted website,
and different laptops do not automatically share their data. Close other VendMatch
copies before launching; the client installation uses `http://127.0.0.1:8766`.
Keep the Browser launcher window open while working.

Default folder: `%LOCALAPPDATA%\Programs\VendMatch AI`.
Vendor data, accounts and review history are kept in its `app\data` folder.
Hosted Chat Agent requires internet access and your own OpenAI key; OpenAI API charges
are separate. Selected questions and evidence are sent to OpenAI when hosted chat is used.
The key entered in the launcher is not saved by VendMatch.

## Updates and uninstall

Close VendMatch and back up the complete `app\data` folder before an update.
Install updates for the same Windows user into the same folder. Updates retain data;
they do not reset an existing workspace. Uninstall through Windows Settings > Apps.
Uninstall retains the data folder, so reinstalling into the same folder restores
access to the retained workspace.

## Pilot build

Version **2026.12.1.1** is an **unsigned pilot installer**. Windows or company security
software may show an unknown-publisher warning or require IT approval. Verify the
download against the published checksum and follow your organization's policy.

Fresh installation, bundled runtime/first-run setup, an upgrade between Browser and
Desktop, and data-preserving uninstall were tested on the development Windows system.
A separate clean client laptop acceptance test is still recommended before broad rollout.

Potential duplicates are candidates for human review, not confirmed duplicate vendors.
Web research is not enabled. Matching groups with more than 100 vendors are excluded
by the current workbook safeguard. Phone matches use the last 10 digits; email-domain
matches are labelled separately; address lines are optional review context.

Third-party software retains its own license notices, included with the installation.
