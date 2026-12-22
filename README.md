# FASST Hyperion for X-Plane 12

Downloads of the **FASST Hyperion**, a fictional Mach 3+ supersonic transport (FL650+, three engines, 300 passengers) designed by Devinci, for X-Plane 12 on **Windows (64-bit) and macOS (Apple Silicon and Intel)**.

**[Download the latest release](https://github.com/Devinci297/FASST-300-Releases/releases/latest)**: take `FASST300_<version>_full.zip` (about 1.4 GB) from the Assets list. The airline liveries and the paint kits are separate downloads on the same page. The other ZIPs there are for the in-sim updater.

## Install

1. Download `FASST300_<version>_full.zip` from the [latest release](https://github.com/Devinci297/FASST-300-Releases/releases/latest).
2. Back up any previous version, then extract the `Devinci_FASST_300` folder into `X-Plane 12/Aircraft`.
3. Start X-Plane and load the Hyperion.

One download serves both platforms: X-Plane loads `plugins/fasst300/win_x64` on Windows and `plugins/fasst300/mac_x64` on a Mac. The Mac plugin is one universal file, signed with a Developer ID and notarized by Apple, so no Terminal step is needed.

## Flight Crew Operating Manual

The Hyperion comes with an illustrated **Flight Crew Operating Manual** (FCOM, about 160 pages): limitations, every system by ATA chapter, the flight deck panel by panel, normal procedures and checklists, every ECAM procedure, performance, a simulator guide and the commands and datarefs for hardware builders.

- **In the aircraft:** `Devinci_FASST_300/Documents/FASST300_FCOM.pdf`, and on both EFBs under **MANUAL** (contents by chapter, page keys, zoom, drag to move round a page).
- **On its own:** `FASST300_<version>_FCOM.pdf` on the [latest release](https://github.com/Devinci297/FASST-300-Releases/releases/latest).

## Cockpit hardware profiles

**CABIN SIGNS** operates the seat-belt and no-mobile selectors together. Each tap cycles both through OFF → AUTO → ON → OFF. If they differ, the next tap sets both to ON. The key shows both settings. Aircraft releases 0.4.0 and 0.4.1 label the second selector NO SMOKING.

**T.O CONFIG** runs the takeoff configuration test. **SPD BRK ARM** stays on Home with ARMED / DISARMED feedback. Flaps and speedbrake extension use your hardware assignments. The bottom-left lighting group contains **BEACON**, **NAV LIGHTS**, **STROBE** (OFF / AUTO / ON), **LAND LIGHTS**, **NOSE LIGHTS**, **DOME LIGHT** and the **LIGHTING** folder.

**Windows aircraft v0.4.1** requires the [ND sync plug-in update](https://github.com/Devinci297/FASST-300-Releases/releases/download/v0.4.1/FASST.Hyperion.0.4.1.ND.Sync.Windows.zip) for XL 1.4.5. With the aircraft unloaded, copy the enclosed `plugins` folder into your v0.4.1 aircraft folder, then load the Hyperion. The key displays a dash when mode feedback is unavailable. For an unpatched or older aircraft, use [XL 1.4.1](https://github.com/Devinci297/FASST-300-Releases/releases/download/v0.4.0/FASST.Hyperion.XL.1.4.1.ppp).

**EFIS RANGE** shows the captain’s ND range in nautical miles. Tap to increase it, or hold for half a second and release to decrease it. **ND MODE** shows the captain’s current ARC, ROSE or PLAN, follows cockpit changes and advances one mode per tap. **PREV C/L** and **NEXT C/L** select the previous or next checklist just like the MCDU. **CHECK ITEM** checks the selected item. Tap **TAXI CAM** to toggle the taxi cameras. Hold for half a second and release to cycle NOSE, REAR, NOSE LEFT and NOSE RIGHT. The key follows the cockpit view even when OFF. Its miniature display uses nose wheels, a rear aircraft silhouette or a runway. A lit left or right pane shows which half contains the camera. **AUTOBRAKE** turns the cockpit selector through OFF, BTV, LO, MED and HI. **BTV** selects the BTV detent directly and shows SELECTED until the aircraft reports ARMED, BRAKING or DONE. **ALL IN/AWAY** operates the ground services. Open **PUSHBACK** for the planner, call/start, stop, resume, direction presets and spot selection.

![Stream Deck XL home layout with 32 keys in four rows of eight](previews/stream-deck-xl/xl-layout.png)

The animation uses sample aircraft states for T.O CONFIG, both cabin-sign selectors, speedbrake arming, dome and strobe lights, EFIS range, battery, AP1, parking brake and taxi camera views.

![Animated XL cabin signs, speedbrake arming, ECAM test, EFIS range, lights and cockpit controls](previews/stream-deck-xl/xl-controls.gif)

The Doors and ground page uses the aircraft’s sidebar icons. Door keys show **CLOSED**, **OPENING**, **OPEN** and **CLOSING**. Vehicle keys show arrival, docking and departure. The wheel chocks show when they are being set or removed.

![XL door, stairs, ground power and chock keys cycling through sample aircraft states](previews/stream-deck-xl/ground-controls.gif)

- **Stream Deck XL 1.4.5** — Open the package in PilotsDeck 0.8.9 Profile Manager, accept the Stream Deck import and enable the X-Plane Web API in PilotsDeck. The 50-page profile includes live FCU readouts, independently lit annunciators and animated cockpit controls. [Download the Stream Deck XL profile (.ppp)](https://github.com/Devinci297/FASST-300-Releases/releases/download/v0.4.1/FASST.Hyperion.XL.1.4.5.ppp)

### miniFCU control map

![Hyperion miniFCU control map showing four push-pull knobs, the altitude increment ring, and nine buttons](previews/minifcu/control-map.png)

<details>
<summary>Read the miniFCU assignments as text</summary>

| Knob | Turn | Push | Pull |
| --- | --- | --- | --- |
| SPD | Set indicated airspeed or Mach | Use managed speed | Use selected speed |
| HDG | Set heading or track | Follow the flight plan (LNAV) | Fly the selected heading or track |
| ALT | Set target altitude | Use managed climb or descent (VNAV) | Use open climb or descent |
| V/S | Set vertical speed or flight path angle | Level off | Engage the selected vertical mode |

The **ALT outer ring** sets each altitude-knob click to 100 or 1,000 feet.

| Button | Hyperion assignment |
| --- | --- |
| SPD/MACH | Switch between indicated airspeed and Mach. |
| HDG/TRK (V/S/FPA) | Switch between heading and vertical speed, or track and flight path angle. |
| AP1 / AP2 | Toggle autopilot 1 or autopilot 2, respectively. |
| A/THR | Toggle autothrust. |
| LOC | Select localizer mode. |
| APPR | Select approach mode. |
| EXPED | Select altitude hold. The button light follows the ALT HOLD lamp. |
| METRIC ALT | Switch the heading reference between true and magnetic. |

</details>

- **miniCOCKPIT miniFCU** — With MobiFlight firmware on the miniFCU, close the miniCOCKPIT Data Link Software and open the profile in MobiFlight Connector. Assign your board serial, load the Hyperion and select **Run**. EXPED operates ALT HOLD, and METRIC ALT switches TRUE/MAG. [Download the miniFCU profile (.mcc)](https://github.com/Devinci297/FASST-300-Releases/releases/download/v0.4.0/FASST.Hyperion.miniFCU.mcc)

## Airline liveries

Ten airline liveries come as their own download, `FASST300_<version>_airline_liveries.zip`, on the [latest release](https://github.com/Devinci297/FASST-300-Releases/releases/latest): United, American, Japan Airlines, British Airways, Air France, Emirates, Qatar, Singapore, Cathay Pacific and Lufthansa.

1. Download the liveries ZIP (about 170 MB for all ten).
2. Extract it into `X-Plane 12/Aircraft`, the same way as the aircraft. Its `Devinci_FASST_300/liveries` folders merge into your copy.
3. Pick the livery in X-Plane's aircraft menu.

Updates keep your liveries. To remove one, delete its folder under `Devinci_FASST_300/liveries`. The airline liveries are fan-made for this free, fictional aircraft; the airline names and logos belong to their owners, who are not connected with this project.

## Paint your own livery

Two paint kits are on the release page:

- `Hyperion_PaintKit_Substance_<version>.zip` for **Adobe Substance 3D Painter**: a ready project with layers for colours, stripes, titles, registrations and logos, the export settings, a drag-and-drop DDS converter and UV guides.
- `Hyperion_PaintKit_Blender_<version>.zip` for **Blender**: a ready project with Paint and Check modes, a decal projector, Export to DDS and UV guides.

Kits 1.1 (with 0.3.1) have the cleaned surface detail, lighter panel lines and a light outflow valve texture. Each kit has a `README_QUICKSTART.md` that goes from opening the project to installing your livery in `Devinci_FASST_300/liveries/<Livery Name>/objects/`. Since 0.3.0 both wings, both fins and the gear doors have their own paint space; liveries made for 0.2.x need repainting there.

## What's in the Hyperion

- **Flight Crew Operating Manual** in the aircraft folder and on the EFB **MANUAL** page.
- **Navigraph Charts on the EFB and cockpit screens** (Windows): the CHARTS page shows charts.navigraph.com full screen; sign in once with your own Navigraph account, no keys or extra software.
- **Autopilot:** the Hyperion's own autopilot flies every mode through the fly-by-wire, with latched flight phases, managed speeds, RNAV / RNP approaches with FINAL APP, published missed approaches after a go-around, procedure leg types, engine-out guidance, RNP / ANP and DME/DME updating.
- **Throttle calibration** for hardware throttles (EFB **SETTINGS > THROTTLE**), with detents the mouse-dragged levers drop into and a click as they do. The thrust levers move back to REV / FULL in reverse.
- **EFB SETTINGS > SIM:** ADIRS alignment time (real, fast, instant), refuel speed, THR RED / ACC heights, linked baro knobs and FD / LS buttons, TCAS autopilot, FLS, an L/DEV scale, and **weights in kg or lb** on every page. **Use yaw axis as tiller** is under NOSEWHEEL STEERING.
- **Routes from AIRAC data:** EFB **FLIGHT PLANS > CREATE** builds a route with a SID, airways and a STAR from the navigation data installed in X-Plane. CREATE ON SIMBRIEF is beside it.
- **Engine display** with a thrust gauge and reheat segment per engine, and EGT, N1, N2 and fuel flow on shared scales.
- **Pop-out screens:** Alt + right click a cockpit screen, or click the top-left screw of its bezel, to open or close it in its own window.
- **FMC:** MCDU MENU, ATSU datalink (CPDLC with a built-in controller, METAR / TAF / ATIS without a logon, Hoppie with a logon), SEC F-PLN, RTA, winds with GFS forecast import, INIT B, holds, Direct To, offsets, PREV / NEXT page keys, approaches drawn to the runway with their missed approach.
- **HUD taxi mode** like a car HUD: route on the ground, the next turn and the taxiway after it (`[A]<----`), an arrow back to the path in a turn, HOLD SHORT signs, runway exits on the rollout, gate docking guidance.
- **Brake to Vacate / Runway Overrun:** pick the exit on the ND (BTV key) for the FMS arrival runway, set the runway condition (AUTO, DRY, WET, CONTAM), and the taxi route to the gate starts from that exit. Callouts included.
- **Hands-off crew** from the gate: ground services, refuelling, PFD and FCU setup, pushback talk with the ground crew, engine start during the push, and a taxi path on the ND. TAXI ONLY to a gate or runway is included.
- **Pitch trim:** AUTO TRIM sets the take-off trim on the ground from the FMS or the CG, the PFD shows PITCH TRIM in degrees with the take-off band, and the trim wheels scroll or drag.
- **Cost index sets the cruise Mach:** CI 0 = M2.70, CI 50 = M3.00 (default), CI 999 = M3.40, with an optional auto step climb.
- **ECAM:** two chronographs (CHR 1 / CHR 2), reheat time, CG RANGE on the CRUISE page, automatic APU, ENGINE and F/CTL pages.
- **Cabin PA** in the captain's voice, with the live altitude and Mach in the cruise and descent announcements.
- **Flight deck:** keyboard drawer that rises over the lap and turns into a meal table, raised armrests, a working coffee cup, new pilot figures, a rearranged pedestal with the speed brake and flap levers beside the centre column, and ENG MASTER switches with FIRE / FAULT lights that move when the crew starts or shuts down the engines.
- **Ground crew:** ramp agent, wing walkers and tug driver with animated hands and wands.

What changed in each version is in the [release notes](https://github.com/Devinci297/FASST-300-Releases/releases).

## Updates

**Windows:** the aircraft checks this page for new releases. Open the EFB **ABOUT & UPDATES** page and choose **Check Now > Install Update**. Only the changed parts are downloaded and every file is checked against the release manifest. Patches install in place: at **Reload Aircraft**, choose **Developer > Reload the Current Aircraft and Art**. Your crew, settings, saves and liveries stay in place. Updating from a beta may ask you to close X-Plane once.

**macOS:** in-sim updates are Windows-only for now. Download the full ZIP and extract it over your existing copy.

The component ZIPs and `fasst300_release_manifest.json` on each release are for the updater. For a manual install, use the full ZIP.

## Known issues

- **Cockpit screens and X-Plane's Zink plugin bridge.** Since 0.2.1 the aircraft picks how it draws its screens by itself (`screens = auto` in `plugins/fasst300/settings.txt`), so the screens should not flicker either way. With **Use Zink plugin bridge** ticked (**Settings > Graphics**) everything works. Without it, the taxi camera pictures, the PFD airport surfaces and the cabin safety video stay blank: tick the option, restart X-Plane and load the Hyperion again to get them. `Log.txt` (main X-Plane 12 folder) says which path was chosen (`FASST300: screens: ...`). If the screens still flicker, post your `Log.txt` with your graphics card and driver version.
- **macOS:** the Navigraph Charts page and the Devinci Charts viewer are Windows-only for now, so the EFB chart pages show a notice on a Mac. Use Navigraph Charts in your browser meanwhile.

## Notes

Work in progress. Free, never sold. For simulation use only.
