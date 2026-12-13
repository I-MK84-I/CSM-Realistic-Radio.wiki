This page explains every setting in `CSMY_Radio.json`, the server settings file for **CSM - Realistic Radio**.

## Contents

- [The settings file](#the-settings-file)
- [Presets](#presets)
- [Net behaviour](#net-behaviour)
- [Sound effects](#sound-effects)
- [Secure nets](#secure-nets)
- [AM air bands](#am-air-bands)
- [Radio eras](#radio-eras)
- [Debug](#debug)
- [Aircraft radios](#aircraft-radios)
- [Vehicle radios](#vehicle-radios)
- [Channel lines](#channel-lines)
- [Prefab matching](#prefab-matching)
- [Recipes](#recipes)
- [Troubleshooting](#troubleshooting)

---

## The settings file

| | |
|---|---|
| **Location** | `$profile:CSMY/CSMY_Radio.json`, a `CSMY` folder inside the server's profile folder |
| **Format** | JSON, every key at the top level |
| **Created** | Automatically on first start, with every key at its default |
| **Applied** | When the scenario starts. Restart the scenario after editing. |
| **Who uses it** | The server only. Players receive the [general settings](#presets) from the server when they join, so their own copy (if any) is ignored. Aircraft and vehicle settings never leave the server. |

**Important:**
- **The mod never rewrites an existing file.** After an update that adds settings, the new keys only take effect at their defaults until you add them to your file by hand. To get a fresh file with every current key, rename your old one and restart; then copy your changes across.
- **A missing key uses its default.** You can delete any key you don't want to change.
- **A syntax error makes the whole file be ignored.** The server log then shows `Could not parse … CSMY_Radio.json - using defaults`. Check commas and quotes with a JSON validator.
- **Out-of-range values are corrected**, not rejected. The limits are given with each setting below.
- **Upgrading from an older version:** if `CSMY_Radio.json` doesn't exist but the old shared `CSMY_Settings.json` has a `"RadioOverhaul"` section, its values are copied into a new `CSMY_Radio.json`. The old section is left alone and can be deleted.

A minimal file that only changes a few things:

```json
{
	"Preset": "Assisted",
	"SecureFactions": "US,UK,FR",
	"VehicleSpeakerVolume": 40
}
```

---

## Presets

| Key | Type | Default |
|---|---|---|
| `Preset` | text | `"Realistic"` |

Picks how strict the radio nets are. Valid values: `Realistic`, `Assisted`, `Custom`. Anything else falls back to `Realistic` with a warning in the log.

| | `Realistic` | `Assisted` | `Custom` |
|---|---|---|---|
| `BusyLockout` | off | on | from file |
| `FloorControl` | off | on | from file |
| `HalfDuplex` | on | on | from file |
| `DoublingInterference` | on | on | from file |
| `CaptureEffect` | on | off | from file |

- **Realistic** works like real VHF FM nets. Anyone can key at any time and nobody is cut off. When two people talk at once, listeners hear interference only if the two signals are close in strength.
- **Assisted** stops people talking over each other. You can't key up on a busy net, the server lets only one person transmit per net, and every overlap is garbled.
- **Custom** uses the five switches below exactly as you set them.

The five switches are **ignored unless `Preset` is `Custom`**. Every other setting on this page works with every preset.

**Suggested training progression:**
1. **Learning:** `Custom` with `BusyLockout` and `FloorControl` on, `CaptureEffect` off, `BusyHoldMs` 1000, `RefusalTone` and `RefusalHint` on.
2. **Building the habit:** `Custom` with `BusyLockout` on, `FloorControl` off, `CaptureEffect` on, `RefusalHint` off, `BusyHoldMs` 600.
3. **Proficient:** `Realistic`.

---

## Net behaviour

A **net** is a frequency plus an encryption key. Two factions on the same frequency but with different keys are separate nets and never affect each other.

| Key | Type | Default | What it does |
|---|---|---|---|
| `BusyLockout` | true/false | `false` | **Custom only.** Refuses to let you key up on a net that has had traffic in the last `BusyHoldMs`. |
| `FloorControl` | true/false | `false` | **Custom only.** The server allows one transmitter per net. Whoever keys second is cut off. |
| `HalfDuplex` | true/false | `true` | **Custom only.** While you transmit, the other channels on your radio go quiet, as a real set can't receive while it transmits. They come back when you release. Channels you muted yourself stay muted. |
| `DoublingInterference` | true/false | `true` | **Custom only.** When two stations are heard on one net at once, an interference sound plays over the voices. |
| `CaptureEffect` | true/false | `true` | **Custom only.** With interference on, it only plays when the two signals are close in strength. A clearly stronger station "captures" the receiver and comes through clean. Has no effect on AM air nets, where every overlap garbles. |
| `CaptureMargin` | number 0–1 | `0.15` | How close two signals must be (in signal quality, 0–1) for interference to play when `CaptureEffect` is on. Larger = more overlaps garble. Tune by ear. |
| `BusyHoldMs` | milliseconds | `600` | How long a net counts as busy after the last sound heard on it. Used by `BusyLockout`. Minimum 100. |
| `FloorMaxHoldMs` | milliseconds | `60000` | Safety release: with `FloorControl` on, a net is freed after this long even if the transmitter never released (for example after a disconnect). Minimum 5000. |
| `DoublingWindowMs` | milliseconds | `300` | A speaker counts as still talking if heard within this window. Used to detect two stations at once. Minimum 100. |
| `RefusalTone` | true/false | `true` | Plays a busy tone, in the keyed channel's ear, when lockout or floor control refuses or cuts your transmission. Only audible when one of those is on. |
| `RefusalHint` | true/false | `false` | Shows an on-screen hint in the same situations. |

Intercoms and the Game Master's editor radio are never affected by any of these.

---

## Sound effects

These work with every preset. They only affect what the listener hears.

| Key | Type | Default | What it does |
|---|---|---|---|
| `SquelchTail` | true/false | `true` | A short burst of hiss when a net goes quiet, like an analogue FM receiver closing its squelch. One of three variants at random. |
| `SquelchTailDelayMs` | milliseconds | `500` | How long a net must be silent before the tail plays. Too short and the tail cuts in during pauses mid-sentence; too long and it feels late. Limits 100–1000. |
| `SignalHiss` | true/false | `true` | A hiss bed under weak, distant stations. The level is set when the transmission starts and stays fixed for that transmission. |
| `HissThreshold` | number 0–1 | `0.7` | Signal quality at or above which there is no hiss. Lower = only very weak stations hiss. Limits 0.05–1. |
| `HissMaxLevel` | number 0–1 | `0.6` | Hiss volume at the weakest signal. Limits 0–1. |
| `KeyBeep` | true/false | `true` | A short beep in your own ear when you key a radio: a high tone for your main push-to-talk, a low tone for the secondary channel. Radio transmissions only (not direct speech or intercom). |
| `ClickOff` | true/false | `true` | A PTT click and a short burst of receive hiss in your own ear when you release. |

Players set each channel's ear (left, right or both) and volume themselves in the radio menu; the sound effects follow those settings.

---

## Secure nets

When a transmission starts on a secure net, listeners hear a short VINSON-style sync burst and beep.

| Key | Type | Default | What it does |
|---|---|---|---|
| `SecureBeep` | true/false | `true` | Turns the secure-net beep on or off. |
| `SecureFactions` | text | `"US,UK"` | Comma-separated faction keys. The radio encryption key of each listed faction counts as secure. The key is looked up in the scenario, so modded factions work. Factions not in the scenario are skipped. |
| `SecureEncryptionKeys` | text | `""` | Comma-separated encryption keys that also count as secure, for radios not tied to a listed faction. With `Debug` on, each net's key is shown in the `Net started` log lines. |

---

## AM air bands

Nets on the aviation bands behave like AM: there is no capture effect, so every overlap garbles, and they use an AM interference sound instead of the FM one. Aircraft VHF and UHF sets always count as AM, whatever frequency they're on.

Frequencies here are in **kHz** (121500 = 121.5 MHz).

| Key | Type | Default | What it does |
|---|---|---|---|
| `AMBand` | true/false | `true` | Turns AM behaviour on. `false` makes every net FM, including aircraft sets. |
| `VHFAMMinKHz` | kHz | `118000` | Bottom of the VHF air band (118 MHz). |
| `VHFAMMaxKHz` | kHz | `156000` | Top of the VHF air band (156 MHz). |
| `UHFAMMinKHz` | kHz | `225000` | Bottom of the UHF military air band (225 MHz). |
| `UHFAMMaxKHz` | kHz | `400000` | Top of the UHF military air band (400 MHz). |

If a minimum is above its maximum, the two are swapped.

---

## Radio eras

Each radio belongs to an era, which decides how it sounds and which effects apply to it. The era is chosen per radio, so 1980s manpacks and modern mesh radios can be used on the same server.

| Era | Sound | Effects |
|---|---|---|
| `80s` | Analogue FM radio voice | Everything on this page |
| `IP` | Clean, wide-band voice with no radio noise | No interference, capture effect, signal hiss, squelch tail or secure beep. Busy lockout, floor control and half duplex still apply. |
| `2000s` | Currently the same as `80s` | Planned: digital sound and effects |

| Key | Type | Default | What it does |
|---|---|---|---|
| `RadioEras` | list of text | see below | Which radios belong to which era, as `"<prefab match>|<era>"`. The first matching line wins. Uses [prefab matching](#prefab-matching). |
| `RadioEraDefault` | text | `"80s"` | Era for every radio not matched by `RadioEras`. An unknown value falls back to `80s` with a warning. |

Era names: `80s`, `2000s`, `IP`. Also accepted: `analog` / `analogue` (80s), `digital` (2000s), `mesh` / `MANET` (IP).

Default:

```json
"RadioEras": [
	"GRS_Radio_MPU5|IP",
	"GRS_Radio_SC4200|IP",
	"GRS_Radio_ANPRC|2000s"
]
```

These cover the GRS Essentials MPU5, SC4200 and AN/PRC radios. The mod doesn't depend on GRS; the lines simply match nothing without it.

---

## Debug

| Key | Type | Default | What it does |
|---|---|---|---|
| `Debug` | true/false | `false` | Writes detailed lines to the log: floor grants and denials, interference on/off, nets starting and ending (with their encryption keys), squelch tails, settings sent to players, radio eras, and aircraft and vehicle seat checks (seat names, helmet checks, sets handed out). Turn it on to set up new vehicles or track down a problem, then off again. |

---

## Aircraft radios

Pilots and crew get hidden headset radios based on their seat. No helicopter prefabs are overridden, so this works alongside other helicopter mods.

Each aircraft has up to four sets:

| Set | Built-in name | Built-in range | What it is |
|---|---|---|---|
| `VHF` | VHF | 118–155.5 MHz | VHF AM air radio |
| `UHF` | UHF | 225–399.5 MHz | UHF AM air radio |
| `FM` | FM | 30–87.5 MHz | VHF FM radio, for talking to ground forces |
| `IC` | Crew Intercom | — | Crew intercom, private to each aircraft |

All sets tune in 0.5 MHz steps. Each aircraft keeps one frequency per set: when one crew member retunes, the others follow.

**Who gets what:**

| Seat | Sets |
|---|---|
| Pilot and copilot | VHF, UHF, FM and intercom, if wearing a flight helmet |
| Door gunners | Intercom |
| Cargo / passengers | Nothing (or the intercom, see `AircraftPassengerIntercom`) |
| AI | Nothing |

| Key | Type | Default | What it does |
|---|---|---|---|
| `AircraftRadios` | true/false | `true` | Turns aircraft radios on or off. |
| `AircraftHelicopters` | list of prefabs | `["Prefabs/Vehicles/Core/Helicopter_Base.et"]` | Which aircraft get radios. The default covers every helicopter built on the base game helicopter, including modded ones. Keep the full path: a short `Helicopter_Base` would also match other mods' own bases. |
| `AircraftHelicoptersExcluded` | list of prefabs | `[]` | Aircraft that never get radios, even if built on a listed prefab. Checked first. |
| `AircraftPilotHelmets` | list of prefabs | `["Helmet_SPH4", "Helmet_ZSh5", "Helmet_ZSh7"]` | Pilots and copilots only get their sets while wearing one of these. Checked when they get in or change seat. An empty list `[]` means no helmet is needed. |
| `AircraftGunnerNeedsHelmet` | true/false | `false` | Door gunners also need one of the `AircraftPilotHelmets` for the intercom. |
| `AircraftChannels` | list of [channel lines](#channel-lines) | see below | Names, ranges and start frequencies of each aircraft's sets, or `off` to remove a set. |
| `AircraftPilotRadios` | true/false | `true` | Pilot and copilot get the VHF, UHF and FM sets. They always get the intercom. |
| `AircraftGunnerIntercom` | true/false | `true` | Door gunners and turret seats get the intercom. |
| `AircraftPassengerIntercom` | true/false | `false` | Cargo seats get the intercom. |
| `AircraftVHFAMDefaultKHz` | kHz | `121500` | VHF start frequency (121.5 MHz guard) where `AircraftChannels` gives none. Kept inside 118–155.5 MHz. |
| `AircraftUHFAMDefaultKHz` | kHz | `243000` | UHF start frequency (243.0 MHz guard) where `AircraftChannels` gives none. Kept inside 225–399.5 MHz. |
| `AircraftFMDefaultKHz` | kHz | `48000` | FM start frequency where `AircraftChannels` gives none. Kept inside 20–87.5 MHz. |
| `AircraftAMRangeM` | metres | `30000` | Transmit range of the VHF and UHF sets. Minimum 100. |
| `AircraftFMRangeM` | metres | `10000` | Transmit range of the FM set. Minimum 100. |
| `AircraftIntercomRangeM` | metres | `30` | Intercom range. Each aircraft's intercom has its own frequency, so this only needs to cover the aircraft. Limits 5–200. |

Default `AircraftChannels` (1980s fits of the base game helicopters):

```json
"AircraftChannels": [
	"UH1H|VHF|VHF ARC-134|118-149.5|121.5",
	"UH1H|UHF|UHF ARC-51|225-399.5|243",
	"UH1H|FM|FM ARC-131|30-75.5|48",
	"UH1H|IC|ICS||",
	"Mi8MT|VHF|R-863 VHF|118-149.5|121.5",
	"Mi8MT|UHF|R-863 UHF|225-399.5|243",
	"Mi8MT|FM|R-828 FM|30-59.5|48",
	"Mi8MT|IC|SPU-7||"
]
```

Any aircraft without a line for a set uses that set's built-in name and range.

> **Old key:** `AircraftPilotSets` (`"<prefab>|AM,FM,IC"`) from earlier versions is still read and turned into `off` lines, with a warning. Replace it with `off` lines in `AircraftChannels`.

---

## Vehicle radios

Ground vehicles use the same system as aircraft, with their own keys.

Each vehicle has up to two radios, an intercom and a speaker:

| Set | Built-in name | Built-in range | What it is |
|---|---|---|---|
| `FM` | FM | 30–87.5 MHz | Main VHF FM radio |
| `FM2` | FM 2 | 30–87.5 MHz | Second FM radio |
| `IC` | Vehicle Intercom | — | Crew intercom, private to each vehicle |
| `SPK` | Speaker | — | Listen-only copies of the FM radios for seats without a radio |

FM sets tune in 0.5 MHz steps and can go as low as 20 MHz (for Soviet sets). Each vehicle keeps one frequency per set, shared by its crew.

Two more options can be set per vehicle in `VehicleChannels`:
- **`GNR`** gives the gunner the same radios as the driver and commander, as if keying through an intercom crew station. Off unless listed.
- **`HLM`** makes the crew (driver, commander, and a gunner with `GNR`) need a crew helmet for any of their sets. Off unless listed.

**Who gets what:**

| Seat | Sets |
|---|---|
| Driver | FM, FM2 and intercom |
| Commander / front passenger (see `VehicleCommanderSeats`) | FM, FM2 and intercom |
| Gunner | Intercom and speaker (or the full radios with `GNR`) |
| Other passengers | Speaker |

**The speaker** follows the front seats' frequencies and can't be retuned or transmitted on. It sounds like a headset (not from a position in the vehicle) and only reaches players seated in the vehicle. Each player can change its volume in the radio menu.

| Key | Type | Default | What it does |
|---|---|---|---|
| `VehicleRadios` | true/false | `true` | Turns vehicle radios on or off. |
| `Vehicles` | list of prefabs | see below | Which vehicles get radios. |
| `VehiclesExcluded` | list of prefabs | see below | Vehicles that never get radios, even if they match `Vehicles`. Checked first. |
| `VehicleChannels` | list of [channel lines](#channel-lines) | see below | Each vehicle's sets: names, ranges, start frequencies, `off`, plus the `SPK`, `GNR` and `HLM` options. |
| `VehicleCommanderSeats` | list of text | see below | Which passenger or turret seat counts as the commander / front passenger. Matched (contains, case ignored) against the seat's display name and compartment names. A turret seat that matches counts as commander, not gunner. |
| `VehicleCrewRadios` | true/false | `true` | Driver and commander get the FM radios and the intercom. |
| `VehicleGunnerIntercom` | true/false | `true` | Gunners (turret seats) get the intercom. |
| `VehiclePassengerIntercom` | true/false | `false` | Other passenger seats get the intercom. |
| `VehicleCrewHelmets` | list of prefabs | `["Helmet_DH132", "Helmet_CVC", "Helmet_TSh4", "BF_Hat_Headset_Crew"]` | Crew helmets for vehicles with `HLM` on: DH-132A CVC (base game, British Forces), RHS CVC, TSh-4 (base game, RHS), British Forces crew headset. Checked when the crew get in or change seat. An empty list means no helmet is needed. |
| `VehicleGunnerNeedsHelmet` | true/false | `false` | In vehicles with `HLM` on, a gunner without `GNR` also needs a crew helmet for the intercom. The speaker never needs a helmet. |
| `VehicleGunnerSpeaker` | true/false | `true` | Gunners hear the vehicle speaker. |
| `VehiclePassengerSpeaker` | true/false | `true` | Other passenger seats hear the vehicle speaker. |
| `VehicleSpeakerVolume` | percent | `60` | Starting volume of the speaker. Players can still change it. Limits 10–100. |
| `VehicleFMDefaultKHz` | kHz | `48000` | FM start frequency where `VehicleChannels` gives none. Kept inside 20–87.5 MHz. |
| `VehicleFM2DefaultKHz` | kHz | `50000` | FM2 start frequency where `VehicleChannels` gives none. Kept inside 20–87.5 MHz. |
| `VehicleFMRangeM` | metres | `10000` | Transmit range of the FM radios. Minimum 100. |
| `VehicleIntercomRangeM` | metres | `15` | Intercom range. Each vehicle's intercom has its own frequency, so this only needs to cover the vehicle. Limits 5–200. |

Default `Vehicles` (base game 1980s US and Soviet vehicles):

```json
"Vehicles": [
	"Prefabs/Vehicles/Wheeled/M998/",
	"Prefabs/Vehicles/Wheeled/M151A2/",
	"Prefabs/Vehicles/Wheeled/LAV25/",
	"M923A1_command",
	"UAZ469",
	"BTR70",
	"BRDM2",
	"Ural4320_command",
	"Ural4320_FIA_command"
]
```

The M998 folder holds the M998, M1025 and M997 Humvees. Only the command versions of the M923A1 and Ural-4320 trucks get radios.

Default `VehiclesExcluded`:

```json
"VehiclesExcluded": [
	"Prefabs/Vehicles/Wheeled/M998/Green/",
	"Prefabs/Vehicles/Wheeled/M998/Tan/",
	"UAZ469_covered_CIV",
	"UAZ469_uncovered_CIV"
]
```

The first two are the DAX Humvees mod's vehicles, which have their own radio system. The last two are the civilian UAZ-469s.

Default `VehicleChannels` (period-correct fits):

| Vehicle | Radios | Intercom | Options |
|---|---|---|---|
| M1025 | AN/VRC-47: RT-524 (48.0) + R-442 AUX (50.0) | VIC-1 | Speaker |
| M997, M998 | AN/VRC-46: RT-524 (48.0) | none | Speaker |
| M151A2 | AN/VRC-46: RT-524 (48.0) | none | Speaker |
| M923A1 command | AN/VRC-47: RT-524 (48.0) + R-442 AUX (50.0) | none | Speaker |
| LAV-25 | AN/VRC-47: RT-524 (48.0) + R-442 AUX (50.0) | VIC-1 | Speaker, `GNR`, `HLM` |
| UAZ-469 | R-123M (38.0) | none | Speaker |
| BTR-70 | R-123M (38.0) | R-124 | Speaker, `GNR`, `HLM` |
| BRDM-2 | R-123M (38.0) | R-124 | Speaker, `GNR`, `HLM` |
| Ural-4320 command | R-123M (38.0) + R-111 (40.0) | none | Speaker |

US sets tune 30–75.5 MHz; the R-123M tunes 20–51.5 MHz and the R-111 20–52 MHz. Soviet vehicles start on 38.0 MHz so the two sides don't share a net by default.

As written in the file (US vehicles; the Soviet lines follow the same pattern):

```json
"VehicleChannels": [
	"M1025|FM|RT-524|30-75.5|48",
	"M1025|FM2|R-442 AUX|30-75.5|50",
	"M1025|IC|VIC-1||",
	"M1025|SPK|Speaker",
	"M997|FM|RT-524|30-75.5|48",
	"M997|FM2|off",
	"M997|IC|off",
	"M997|SPK|Speaker",
	"M998|FM|RT-524|30-75.5|48",
	"M998|FM2|off",
	"M998|IC|off",
	"M998|SPK|Speaker",
	"LAV25|FM|RT-524|30-75.5|48",
	"LAV25|FM2|R-442 AUX|30-75.5|50",
	"LAV25|IC|VIC-1||",
	"LAV25|SPK|Speaker",
	"LAV25|GNR|on",
	"LAV25|HLM|on",
	"BTR70|FM|R-123M|20-51.5|38",
	"BTR70|FM2|off",
	"BTR70|IC|R-124||",
	"BTR70|SPK|Speaker",
	"BTR70|GNR|on",
	"BTR70|HLM|on"
]
```

The M1025 and M997 lines come before the M998 ones on purpose: their prefabs sit in the M998 folder, so `M998` matches them too.

Default `VehicleCommanderSeats`:

```json
"VehicleCommanderSeats": [
	"passenger_r01",
	"commander",
	"codriver",
	"co-driver",
	"frontpassenger",
	"front_passenger",
	"passengerfront",
	"passenger_front"
]
```

`passenger_r01` is the front right seat of the Humvee, M151A2 and M923A1. `commander` covers the LAV-25, BTR-70 and BRDM-2 commander seats.

---

## Channel lines

`AircraftChannels` and `VehicleChannels` use the same line format:

```
"<prefab match>|<set>|<name>|<min MHz>-<max MHz>|<start MHz>"
```

| Field | What it is |
|---|---|
| **prefab match** | Which aircraft or vehicles the line applies to (see [Prefab matching](#prefab-matching)). `*` matches every aircraft or vehicle. |
| **set** | Aircraft: `VHF`, `UHF`, `FM`, `IC`. Vehicles: `FM`, `FM2`, `IC`, `SPK`, `GNR`, `HLM`. |
| **name** | The name players see in the radio menu. `off` removes the set from those aircraft or vehicles. Leave it empty to keep the built-in name. |
| **range** | Lowest and highest frequency in MHz, for example `30-75.5`. Leave it empty to keep the built-in range. The range must sit inside what the set can tune (VHF/UHF: 118–399.5, FM/FM2: 20–87.5); it's snapped to 0.5 MHz steps. |
| **start** | Frequency in MHz the set starts on when the vehicle is first crewed. Leave it empty to use the default key. |

Rules:
- **For each set, the first matching line wins.** Put specific aircraft or vehicles before `*` lines, and child prefabs before their parents.
- Trailing fields can be left off. `"M998|FM2|off"` is a complete line.
- The intercom (`IC`) only uses a name (or `off`). `"UH1H|IC|ICS||"` names it; `"*|IC|off"` removes the intercom from every aircraft.
- **`SPK`** only reads a name or `off`. The name is added after each FM radio's name: with `"M1025|SPK|Speaker"`, the gunner hears "RT-524 Speaker" and "R-442 AUX Speaker".
- **`GNR` and `HLM`** are switches: `"LAV25|GNR|on"` turns the option on for that vehicle. They're off for any vehicle without a line.
- Bad lines are skipped with a warning in the log.

Examples:

```json
"SA342_GAZELLE|FM|off"
"SA342_GAZELLE|VHF|VHF TRAP 138|118-155.5|121.5"
"*|FM|FM Ground||"
"M998|SPK|off"
```

---

## Prefab matching

Every prefab list (`AircraftHelicopters`, `Vehicles`, helmet lists, `RadioEras`, the first field of channel lines and so on) is matched the same way:

- **Contains, case ignored.** `uh1h` matches `Prefabs/Vehicles/Helicopters/UH1H/UH1H.et`.
- **The prefab and every prefab it inherits from are checked.** Listing a base prefab covers every variant built on it, including ones from other mods.
- **Folders work.** `Prefabs/Vehicles/Wheeled/M998/` matches everything inside that folder.

Be careful with short names: `Helicopter_Base` would also match a mod's `AUS_Helicopter_Base`. Use a full path when a short name is ambiguous.

To find a vehicle's prefab and seat names, turn `Debug` on, get in, and read the log. Each seat check logs the vehicle's prefab chain and the seat's names.

---

## Recipes

**Add a vehicle**
1. Add a prefab match to `Vehicles`.
2. Add its lines to `VehicleChannels`, above any line that would also match it.
3. Get in the passenger seat next to the driver with `Debug` on. If that seat's name isn't covered by `VehicleCommanderSeats`, add it.

```json
"Vehicles": [ "...", "MyTruck_command" ],
"VehicleChannels": [
	"MyTruck_command|FM|RT-524|30-75.5|48",
	"MyTruck_command|FM2|off",
	"MyTruck_command|IC|off",
	"MyTruck_command|SPK|Speaker",
	"..."
]
```

**Remove radios from one vehicle**

```json
"VehiclesExcluded": [ "...", "MyTruck_ambulance" ]
```

**No helmets needed anywhere**

```json
"AircraftPilotHelmets": [],
"VehicleCrewHelmets": []
```

**Give a modded aircraft its own radio names**

```json
"AircraftChannels": [
	"MyHelicopter|VHF|ARC-186|118-149.5|121.5",
	"MyHelicopter|UHF|ARC-164|225-399.5|243",
	"MyHelicopter|FM|ARC-201|30-87.5|48",
	"...the default lines..."
]
```

If the aircraft isn't built on the base game helicopter, also add it to `AircraftHelicopters`.

**Make every radio sound modern**

```json
"RadioEraDefault": "IP"
```

**Turn off everything except the sound effects**

```json
"Preset": "Custom",
"HalfDuplex": false,
"DoublingInterference": false,
"AircraftRadios": false,
"VehicleRadios": false
```

---

## Troubleshooting

| Problem | Check |
|---|---|
| Changes have no effect | Restart the scenario. Make sure you edited the **server's** file (in the server profile folder), and that the log doesn't say `Could not parse`. |
| A new setting from an update does nothing | The mod never adds keys to an existing file. Add the key by hand. |
| Pilot gets no radios | Check the helmet. With `Debug` on, the log shows `helmet check: wearing … - flight helmet: false`. Add the helmet to `AircraftPilotHelmets`. |
| Front passenger only gets the speaker | Their seat isn't in `VehicleCommanderSeats`. Read the seat names from the `seat names` log line and add one. |
| A vehicle gets no radios | With `Debug` on, look for `not a listed vehicle (or excluded)`. The line shows its prefab chain; add a match to `Vehicles` or remove the one catching it in `VehiclesExcluded`. |
| Wrong set names or ranges on a vehicle | An earlier line in `VehicleChannels` matches it first. Move its own lines higher. |
| No secure beep | With `Debug` on, look for the `SecureFactions: '…' uses radio encryption key …` lines. A faction missing from the scenario is skipped. |
| Squelch tail cuts in mid-sentence | Raise `SquelchTailDelayMs`. |
