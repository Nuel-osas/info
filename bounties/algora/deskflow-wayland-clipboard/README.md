# Deskflow Wayland Clipboard via XDG Desktop Portal ($5,000)

## Status: CLOSED / COMPLETED -- BOUNTY REMOVED
**Last checked:** 2026-03-22

The issue was closed on 2026-03-22 (today) as completed and merged into milestone 1.27.0. **IMPORTANT:** The maintainers explicitly removed the bounty and are NOT accepting bounty claims on this issue. A pinned comment warns:

> "Bounty hunters: We are not accepting bounties on this PR. We tried removing the bounty on Algora.io, but their app is buggy and errors when we try to delete the bounty."

## GitHub Issue Link
https://github.com/deskflow/deskflow/issues/8031

## What Needs To Be Done
**This issue is CLOSED and the bounty has been explicitly REMOVED.** For historical reference:

The task was to add clipboard (copy/paste) support between Deskflow server and client machines running on Wayland via the XDG Desktop Portal. This required work across multiple projects:

1. **XDG Desktop Portal:** Add clipboard support to the portal specification and implementation (the portal was missing clipboard APIs entirely)
2. **Mutter compositor (GNOME):** Implement the clipboard portal backend for Mutter
3. **KWin compositor (KDE):** Implement the clipboard portal backend for KWin
4. **libportal:** Add clipboard API support to the libportal library
5. **Deskflow:** Integrate with the new portal clipboard APIs to enable cross-machine clipboard sharing on Wayland

The implementation was staged in PR #9431, waiting on libportal to land the needed PR.

## Tech Stack Required
- **C/C++** (Deskflow, Mutter, KWin, xdg-desktop-portal, libportal)
- **D-Bus** (XDG Desktop Portal communication mechanism)
- **Wayland protocol** knowledge
- **CMake** (Deskflow build system)
- **Meson** (GNOME/libportal build system)
- **Linux desktop development** (GNOME/KDE internals)

## Acceptance Criteria
- Clipboard (copy/paste) works between Deskflow server and client on Wayland
- Must work on both GNOME (Mutter) and KDE (KWin) desktop environments
- Changes needed in upstream projects (xdg-desktop-portal, libportal, Mutter, KWin) must be upstreamed

## How to Claim
**DO NOT attempt to claim this bounty.** The maintainers have explicitly stated they are not accepting bounty claims. The issue is closed and the work was completed internally.

## Competition
- 118 comments on the issue -- extremely high activity
- The bounty attracted many low-effort AI-generated PRs, which led the maintainers to remove it
- 36 reactions (30 thumbs up, 6 eyes)
- The implementation was ultimately done by the Deskflow team via PR #9431

## Estimated Effort
- 2-4 weeks (cross-project work spanning Deskflow, xdg-desktop-portal, libportal, and compositor backends)

## Getting Started
N/A -- issue is closed and bounty is removed.

## Tips / Approach
For future reference and similar portal work:
- XDG Desktop Portal is the standard mechanism for sandboxed/Wayland apps to access system features
- Clipboard support requires changes at multiple layers: portal spec, portal impl, compositor backends, and consumer apps
- The libportal library provides a high-level API for portal interactions
- Flatpaks are also affected since they must use the portal system to communicate with the host

## Links
- **Repository:** https://github.com/deskflow/deskflow
- **Issue:** https://github.com/deskflow/deskflow/issues/8031
- **Implementation PR:** https://github.com/deskflow/deskflow/pull/9431
- **Algora Page (bounty removed):** https://algora.io/deskflow/home
- **Wayland Known Bugs Discussion:** https://github.com/deskflow/deskflow/discussions/7499
- **Related Issue (Input Capture Portal):** https://github.com/deskflow/deskflow/issues/8032
- **Related Issue (Remote Desktop Portal):** https://github.com/deskflow/deskflow/issues/8869
- **Funding Page:** https://github.com/deskflow/deskflow/wiki/Funding
- **XDG Desktop Portal:** https://github.com/flatpak/xdg-desktop-portal
