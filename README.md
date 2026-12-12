<h1 align="center">Sluice</h1>

<p align="center"><b>Reads flow. Writes to production stop.</b><br>
A fast desktop database client that knows which server is production.</p>

<p align="center">
  <a href="https://github.com/yethusoe91/Sluice-releases/releases/latest"><b>Download for macOS and Linux</b></a>
  ·
  <a href="https://github.com/yethusoe91/Sluice-releases/releases">Release notes</a>
</p>

<p align="center"><img src="docs/screenshot.png" alt="Sluice on a production connection marked PROD and read-only, filtering 240,000 invoices by status with row counts per value" width="900"></p>

## Databases

PostgreSQL · MySQL · MariaDB · SQLite · Redis

## Why Sluice

Every connection is tagged **local**, **staging** or **production**, and production is **read-only** until you unlock it for a few minutes. A write has to get past three independent gates:

| Gate | What it stops |
|---|---|
| **1. Interface** | Edits, deletes and structure changes are locked before any SQL is written. |
| **2. Parser** | Every statement is parsed, not keyword-matched: side-effect functions, `EXPLAIN ANALYZE DELETE`, `SELECT … FOR UPDATE`, MySQL executable comments and stacked statements count as writes. |
| **3. Session** | The database session itself runs read-only, even for a superuser, so a custom function that writes is refused by the server. |

## Features

- **Fast grid** with exact paging over millions of rows, and filters that suggest values with their counts
- **Structure editor** that shows the SQL first and applies every change in one transaction
- **ER diagrams**, **schema compare** with migration SQL, and **server activity**
- **Query editor** with autocomplete, Explain, charts, saved queries and history; a script's SELECTs each get their own result tab, and psql and sqlite3 commands such as `\dt` and `\d table` work
- **Edit query results** of a plain single-table SELECT; before committing, Sluice re-reads the rows and stops if someone else changed them
- **Plan compare**: explain again after adding an index and see cost, time and full scans before → after
- **Copy as** CSV, JSON, Markdown, INSERT or UPDATE statements, or an `IN (…)` list of the keys
- **Exact values**: 64-bit integers and `DECIMAL(65,30)` are never rounded
- **SSH tunnels and TLS** (remote hosts verify certificates by default), passwords in an encrypted vault keyed by the macOS keychain or GNOME Keyring
- **Query builder**: pick a table, joins, columns and filters, and Sluice writes the SELECT, no AI needed
- **Ask AI** (optional): describe a query and your own Claude Code writes the SQL
- **Native look**: Mac system fonts, neutral light and dark themes, and a sidebar in two columns or one tree
- **Nothing connects on its own**: at launch your tabs come back but every database stays closed until you click Connect

## Install

### macOS

Download the `.dmg` from the [latest release](https://github.com/yethusoe91/Sluice-releases/releases/latest), drag **Sluice** into Applications and open it. The app is signed and notarized by Apple, so it opens without warnings.

One universal app for Apple Silicon and Intel Macs.

### Linux (beta)

For x86_64, Ubuntu 22.04 or newer (other distributions with the same libraries should work too). From the [latest release](https://github.com/yethusoe91/Sluice-releases/releases/latest), pick one:

- **.deb** (Ubuntu, Debian): `sudo apt install ./Sluice_<version>_amd64.deb`, then open Sluice from your applications.
- **AppImage** (any distribution): `chmod +x Sluice_<version>_amd64.AppImage`, then run it. Ubuntu 24.04 needs `sudo apt install libfuse2t64` for AppImages.

Saved passwords need a Secret Service keyring, such as GNOME Keyring, which Ubuntu Desktop has. Shortcuts use Ctrl instead of ⌘. Linux support is new: please report anything that looks wrong.

## Updates

If you allow it on first launch, Sluice checks this repo for a new version at launch and while it runs (at most every 12 hours), and from **Sluice → Check for Updates…**. A new version shows as an **↓ Update** button in the title bar; click it for the release notes, and Sluice installs only after you confirm. Updates are signed: Sluice refuses any update not signed with its own key. You can turn automatic checks off in the update dialog.

## Privacy

- No analytics, tracking or crash reporting.
- Apart from connecting to your own databases when you click Connect, the only network request Sluice makes is the update check to GitHub, and only after you allow it: Sluice asks once on first launch and contacts nothing until you answer.
- **Ask AI** is off until you use it. It sends table, column and function names, types, keys, approximate row counts, your request and the SQL in the editor to Claude through your own Claude Code. It never sends rows, passwords or connection details.
