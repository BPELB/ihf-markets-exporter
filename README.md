# iHomefinder Markets Exporter

A WordPress plugin that pulls a site's **iHomefinder markets** (hotsheets and saved searches) and exports them to a CSV spreadsheet.

Built by [Brandon Emmons](https://brandonemmons.com) with Claude Code. Part of a toolkit for moving real estate sites from IDX Broker to iHomefinder: the exported market list supplies the market IDs and URLs needed to rebuild every listing page on the new platform.

## What it does

- Connects to iHomefinder's WordPress service using the authentication token the **Optima Express** plugin already saved, so in most cases no key entry is needed.
- Falls back to an iHomefinder registration key entered on its settings screen when no token is found.
- Keeps only the site's own market pages and filters out iHomefinder's infrastructure links.
- Shows the list in the WordPress admin and exports it to CSV.

## Setup

1. Install and register **Optima Express** (iHomefinder's WordPress plugin) with the client's iHomefinder account.
2. Upload this plugin folder to `wp-content/plugins/` and activate it.
3. Open **iHF Markets** in the admin menu, fetch the markets and export to CSV.

Only administrators can save settings or fetch markets.

## Changelog

**3.3**
- Added: administrator permission checks on saving settings and fetching markets.

**3.2**
- Exports only the site's market pages; skips iHomefinder infrastructure links.

## License

GPL-2.0+
