# CUBIX — Changelog

All dates are 18 December 2026 (Europe/Berlin). Version numbers below refer to development builds, including prototypes that were superseded.

**Latest published:** v1.1.7.1 · Abilities Update  
**Latest confirmed launch:** [v1.1.7.1](https://github.com/TWCodeDev/Newtestcubix/blob/10f0b703889991cb5ad668045413392583497aa1/SpyV1) · Abilities Update  
**Interface:** WindUI · Free  
**Source:** [SpyV1](SpyV1)

## v1.1.7.1 — Abilities Update

**Status:** The user confirmed that the commit-specific build launched in Roblox. The SpyV1 file on main matched that build byte for byte at verification.

### Added
- New **Abilities** tab with four controls, bringing the dashboard to six tabs.
- **Invisibility (local):** hides character parts and decals on the local screen, records original transparency values, and restores them on disable, character removal or dashboard closure. New character descendants are handled by events.
- **Super Speed:** adjustable WalkSpeed from 16 to 60 studs/s, with a default of 32 while enabled.
- **Super Jump:** adjustable target jump height from 8 to 36 studs, default 16. Supports both JumpHeight and JumpPower modes using the current gravity.
- **Teleportation Tool:** one-shot touch or mouse selection of open, level ground within 100 studs. Checks the landing area; tapping the button again cancels selection.
- Character respawn handling and restoration of saved movement settings.

### Performance and compatibility
- Retains v1.1.7's lightweight monitoring, manual FPS measurement, frame history, batched opt-in player-list refresh, and duplicate-instance protection.
- New abilities use input and character events, with no permanent per-frame movement or visibility loop.
- Existing Home, Performance, Visuals, Settings and Players tabs remain available.
- Version header, console startup message and WindUI author label all show v1.1.7.1.

### Known limitations
- Invisibility changes only the local view; it does not hide the avatar from other players.
- Game/server movement rules can override client-side speed, jump or position changes.
- Teleport destinations must be loaded locally and have an open landing area.
- WindUI startup requires a runtime supporting the existing HTTP/dynamic Lua loader.
- Mobile performance and individual abilities still need separate confirmation. The previous performance baseline is v1.1.7.

### Verification
- Mocked Lua tests covered toggling/restoring speed, both jump modes, transparency, character respawn, cleanup, one-shot teleport input, ignored UI taps, player actions and performance sampling.
- The published source blob matches the tested local artifact (96dafcdc3448feb603ebb131677ec38766fd8154).
- [Release commit](https://github.com/TWCodeDev/Newtestcubix/commit/10f0b703889991cb5ad668045413392583497aa1).

## v1.1.7 — Performance Update

**Status:** Stable, confirmed by user after live testing.

- Moved the periodic FPS/ping display out of the WindUI layout into a lightweight on-screen counter.
- Added a one-shot three-second FPS measurement, and frame history showing frames of at least 100 ms, maximum frame duration and player-list rebuilds.
- Made automatic player refresh opt-in, with a ten-second batch delay.
- Retained player selection, teleport, spectate, FOV, crosshair and account/session information.
- Simulated one hour of frame callbacks. User reported the previously observed freezes were resolved.

## v1.1.6 — Performance Hotfix

- Removed always-running frame callbacks from idle monitoring and spectating behavior.
- Used character lifecycle events to stop spectating.
- Disabled live monitoring by default and made FPS measurement temporary.
- Batched player-list refreshes, skipped unchanged lists and added duplicate-instance protection.
- Cleaned up connections and visual overlays. User reported substantial improvement, with occasional long-duration spikes remaining.

## v1.1.5 — Players Update

- Added searchable player list with display names and usernames.
- Added automatic updates on join/leave and manual refresh.
- Added teleport to selected player with nearby landing checks and a local result check.
- Added spectate/return-camera controls and handling for departing or respawning targets.
- Preserved previous visual and performance functionality. User confirmed the build worked but reported severe FPS drops.

## v1.1.4 — Client Edition

- Restored the externally hosted WindUI initialization path previously confirmed to launch.
- Removed dependency on a WindUI module in ReplicatedStorage.
- Replaced unavailable server age with dashboard session duration.
- Added live movement readings and experimental run/jump/flight simulations. These simulations did not move the live character and were superseded by v1.1.5.
- Retained startup diagnostics and visual controls.

## v1.1.3 — WindUI Edition

- Restored the WindUI interface and removed the dashboard's owner/tester filter.
- Kept local movement experiments and console diagnostics.
- Required WindUI as a locally installed module. This dependency prevented launch in the user's test environment.

## v1.1.2 — Access Hotfix

- Allowed the general dashboard to open even when movement access was unavailable.
- Displayed the current account and the reason movement access was denied.
- Retained optional WindUI with a fallback interface and local diagnostics.
- Superseded after feedback requesting WindUI-only presentation.

## v1.1.1 — Local Movement Experiment

- Added local movement controls without a separate server script in the test-place configuration.
- Included movement restoration and diagnostics.
- Included optional WindUI and a fallback interface.
- Owner/tester filtering prevented the requested dashboard from opening in the test session.

## v1.1.0 — Movement Update

- Introduced revised client/server movement system for authorized test places.
- Included speed, jump, flight, low gravity and dash controls.
- Added server-side test access and client diagnostics.
- Required a server component for authoritative motion; did not meet the later client-only requirement.

## v1.0.8 — Initialization Fix

- Restored external WindUI loading alongside locally installed module handling.
- Improved startup and movement dependency diagnostics.
- Continued compatibility with the v1.0.6 server component.

## v1.0.7 — Diagnostics Update

- Added transition-based fault reporting and wrapped UI callbacks with error reporting.
- Added manual diagnostics and checks for movement dependencies, access and character state.
- Retained compatibility with the v1.0.6 server component.

## v1.0.6 — Movement Rework

- Refined client/server movement controls.
- Added apply and restore-defaults actions with explicit server-status feedback.
- Included ground dash and touch/keyboard support.
- Required the matching server component.

## v1.0.5 — Compatibility Build

- Tested alternate WindUI startup paths.
- Included experimental local and server-assisted movement implementations.
- Retained camera, crosshair, player and performance dashboard features.
- Superseded by the v1.0.6 movement rework.

## v1.0.4 — Studio Test Build

- Built a Studio-only local movement test version.
- Added character motion controls and restoration.
- Retained diagnostics around local library initialization.

## v1.0.3 — Movement Prototype

- Introduced movement controls and a separate client/server implementation.
- Provided Studio model and text-based development builds.
- Included prototype movement and dash controls.

## v1.0.2 — First Working Dashboard

**Status:** User confirmed successful launch.

- Separated the dashboard from the Studio installation workflow.
- Added account age, FPS, network ping, adjustable camera FOV, customizable crosshair and monitoring settings.
- Showed server age only when a server-provided timestamp existed; otherwise showed dashboard session duration.
- Added cleanup and initialization diagnostics.

## v1.0.1 — Dashboard Prototype

- Introduced functional dashboard and early installation workflow.
- Startup depended on the Studio installer; running it in an active session produced a startup error.
- Superseded by the separately launched dashboard.

## v1.0.0 — Initial Prototype

- Created the CUBIX WindUI dashboard.
- Added Home, Main, Player, Fun and Settings tabs with placeholder controls.
- Confirmed the WindUI window appeared in the test environment.
