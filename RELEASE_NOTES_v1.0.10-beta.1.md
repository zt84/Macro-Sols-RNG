# Sol's RNG Control Center — BETA 1.0.10

## Merchant detection latency fix

- Merchant OCR now uses its own fixed target interval of 1.0 second and no longer follows the general `PollSeconds` display/RPC setting. A screen interval of 30 or 60 seconds can no longer slow merchant scanning. One second is a target start-to-start cadence; a slow capture/OCR cycle can still take longer, and cycles above 2.5 seconds are logged.
- Merchant Discord notifications are dispatched outside the capture/OCR thread. Up to eight webhook destinations can be processed concurrently, so a slow or unreachable webhook no longer pauses merchant scanning.
- The application logs its target scan cadence and reports OCR cycles taking more than 2.5 seconds, making slow Windows capture/OCR work easier to diagnose.
- Merchant webhook HTTP requests run in a bounded background worker pool, so a slow Discord endpoint does not pause the live OCR scan.

## Included functionality

- Mari, Jester, and Rin merchant announcements with startup baseline and duplicate protection.
- Multiple Discord webhook destinations per category.
- Biome and aura notifications, including aura rarity filtering.
- French and English interface, guided Home page, FAQ, diagnostics, and tests.

## Beta limitations

- This release still requires real-world testing on Windows 10/11 64-bit.
- Detection depends on the visible Roblox chat area, OCR quality, and Windows capture behavior.
- The executable is unsigned; only download it from this repository's Releases page. Do not disable Windows security tools to run it.
