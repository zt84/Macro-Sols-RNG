# Sol's RNG Control Center — BETA 1.0.11

## Patch page and GitHub update checks

- The Patch page now checks the public GitHub Releases for `zt84/Macro-Sols-RNG` when the app starts.
- A manual **Check for updates** action is available on the Patch page.
- A red `!` marker appears only when a release newer than the installed build is found and has not yet been viewed. The viewed release tag is remembered locally.
- The Patch page displays the release name, tag, publication date and release notes in the selected app language where available.
- The GitHub button opens the official release page. Downloads and installation remain manual; the app never downloads or executes an update automatically.
- The check reads public release metadata only. It does not send configuration files, webhook URLs, Roblox links, role IDs or personal logs.

## Important

This remains a beta release. The app needs an internet connection to check GitHub. If GitHub is unavailable or rate-limits the request, the app continues to work and the Releases page can be opened manually.
