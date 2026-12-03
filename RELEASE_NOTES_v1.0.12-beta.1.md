# Sol's RNG Control Center — BETA 1.0.12

## Patch page fix

- Fixed stacked scroll areas during GitHub release checks.
- The Patch page now destroys its previous content before every refresh.
- Only one scrollable area and one vertical scrollbar should remain visible, both at startup and after GitHub responds.
- Release checks continue to read public GitHub Release metadata only.
- Updates remain manual: no EXE or ZIP is downloaded or executed automatically.

## Verification

- Added a regression check to prevent Patch pages from stacking.
- Version comparison scenarios cover a local build ahead of GitHub, an up-to-date build, and a newer release.
- Run the automated suite from the source ZIP before publishing; validate the Windows build and EXE launch on 64-bit Windows 10/11.

## BETA

This version is still beta software. OCR capture, BloxstrapRPC, Discord, and performance can vary between PCs. Review the notes and download only from this official page.
