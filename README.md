# FASST Hyperion for X-Plane 12

Downloads of the **FASST Hyperion**, a fictional Mach 3+ supersonic transport (FL650+, three engines, 300 passengers) designed by Devinci, for X-Plane 12 on **Windows (64-bit) and macOS (Apple Silicon and Intel)**.

**[Download the latest release](https://github.com/Devinci297/FASST-300-Releases/releases/latest)**: take `FASST300_<version>_full.zip` (about 1.1 GB) from the Assets list. The other ZIPs there are for the in-sim updater.

## Install

1. Download `FASST300_<version>_full.zip` from the [latest release](https://github.com/Devinci297/FASST-300-Releases/releases/latest).
2. Back up any previous version, then extract the `Devinci_FASST_300` folder into `X-Plane 12/Aircraft`.
3. Start X-Plane and load the Hyperion.

One download serves both platforms: X-Plane loads `plugins/fasst300/win_x64` on Windows and `plugins/fasst300/mac_x64` on a Mac. The Mac plugin is one universal file, signed with a Developer ID and notarized by Apple, so no Terminal step is needed.

## What's in the Hyperion

- **FMC:** MCDU MENU, ATSU datalink (CPDLC with a built-in controller, METAR / TAF / ATIS without a logon, Hoppie with a logon), SEC F-PLN, RTA, winds, INIT B, holds, Direct To, offsets.
- **HUD taxi mode** like a car HUD: route on the ground, taxiway and HOLD SHORT signs, runway exits on the rollout, gate docking guidance.
- **Brake to Vacate / Runway Overrun** with wet and contaminated runways from the weather, and their callouts.
- **Hands-off crew**, including TAXI ONLY to a gate or runway.
- **Flight deck:** keyboard drawer that rises over the lap and turns into a meal table, raised armrests, a working coffee cup, new pilot figures.

What changed in each version is in the [release notes](https://github.com/Devinci297/FASST-300-Releases/releases).

## Updates

**Windows:** the aircraft checks this page for new releases. Open the EFB **ABOUT & UPDATES** page and choose **Check Now > Install Update**. Only the changed parts are downloaded and every file is checked against the release manifest. Patches install in place: at **Reload Aircraft**, choose **Developer > Reload the Current Aircraft and Art**. Your crew, settings, saves and liveries stay in place. Updating from a beta may ask you to close X-Plane once.

**macOS:** in-sim updates are Windows-only for now. Download the full ZIP and extract it over your existing copy.

The component ZIPs and `fasst300_release_manifest.json` on each release are for the updater. For a manual install, use the full ZIP.

## Known issues

- **Cockpit screens and X-Plane's Zink plugin bridge.** Since 0.2.1 the aircraft picks how it draws its screens by itself (`screens = auto` in `plugins/fasst300/settings.txt`), so the screens should not flicker either way. With **Use Zink plugin bridge** ticked (**Settings > Graphics**) everything works. Without it, the taxi camera pictures, the PFD airport surfaces and the cabin safety video stay blank: tick the option, restart X-Plane and load the Hyperion again to get them. `Log.txt` (main X-Plane 12 folder) says which path was chosen (`FASST300: screens: ...`). If the screens still flicker, post your `Log.txt` with your graphics card and driver version.
- **macOS:** the Devinci Charts viewer is Windows-only for now, so the EFB chart pages stay empty on a Mac.

## Notes

Work in progress. Free, never sold. For simulation use only.
