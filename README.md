# Flyable AH-64 Apache

Flyable two-seat AH-64 Apache attack helicopter mod for *Insurgency: Sandstorm* ([mod.io](https://mod.io/g/insurgencysandstorm/m/yisi)).

This mod adds a flyable two-seat **AH-64 Apache** attack helicopter to *Insurgency: Sandstorm*, featuring dedicated Pilot and Gunner roles, Hydra 70 rocket salvos, a full-traverse M230 30mm chain gun turret, TADS 1x/2x/4x optical zoom, white-hot FLIR thermal imaging, in-flight seat switching, and a custom dual-seat HUD.

To take off, power up the engine by holding **W**, and then thrust upward by holding **Left Shift**. Press **Left Alt** to toggle Auto Hover.

## Screenshots

| Pilot Cockpit HUD & Hydra 70 | Gunner TADS White-Hot FLIR (2.0x) |
|---|---|
| ![Pilot Cockpit HUD](docs/screenshots/01_pilot_cockpit_hud.jpg) | ![Gunner TADS White-Hot FLIR 2.0x](docs/screenshots/02_gunner_flir_white_hot_1.jpg) |

| Gunner TADS White-Hot FLIR (Courtyard) | Gunner TADS Day Mode (2.0x) | Gunner TADS Day Mode (4.0x) |
|---|---|---|
| ![Gunner TADS White-Hot FLIR Courtyard](docs/screenshots/03_gunner_flir_white_hot_2.jpg) | ![Gunner TADS Day Mode 2.0x](docs/screenshots/04_gunner_tads_day_2x.jpg) | ![Gunner TADS Day Mode 4.0x](docs/screenshots/05_gunner_tads_day_4x.jpg) |

## Features
- **Pilot Seat**: Full helicopter flight controls + **Hydra 70 Rockets** (38 rockets total, 19 twin-rocket salvos, 25s auto-reload) + flight HUD (airspeed in km/h, AGL altitude in meters, pitch/roll attitude ladder, and a rocket ammo/reload counter).
- **Gunner Seat (TADS)**: **M230 30mm Chain Gun** (625 RPM, full turret traverse with parallax convergence) + **1.0x / 2.0x / 4.0x** optical zoom + **White-Hot FLIR Thermal Imaging** (enemy & vehicle heat signatures, movement-based heat tiers, 25s corpse cooling, dim friendly IFF silhouettes, depth-based occlusion, and clean CustomDepth restoration for theater mod compatibility).
- **In-Flight Seat Switching**: Press **F5** (Pilot) or **F6** (Gunner) to switch seats while flying. When both seats are occupied, the Pilot and Gunner can safely swap seats mid-air by pressing **F6** and **F5**, respectively, within 3 seconds of each other.

## Controls

### Flight Controls (Pilot)
- **W**: Engine Power Up
- **S**: Engine Power Down
- **Left Shift**: Thrust Up
- **Z**: Thrust Down
- **A**: Yaw Left
- **D**: Yaw Right
- **Up Arrow**: Pitch Down
- **Down Arrow**: Pitch Up
- **Left Arrow**: Roll Left
- **Right Arrow**: Roll Right
- **Left Alt**: Auto Hover

### Weapons, Seats & TADS
- **Spacebar** *(Pilot)*: Fire Hydra 70 Rockets (2-rocket salvo)
- **Left Mouse Button** *(Gunner)*: Fire M230 30mm Chain Gun
- **Right Mouse Button** *(Gunner)*: Cycle TADS Optical Zoom (`1.0x` / `2.0x` / `4.0x`)
- **; (Semicolon)** *(Gunner)*: Toggle FLIR Thermal Imaging (`DAY` / `WHITE HOT`)
- **F5**: Switch to Pilot Seat
- **F6**: Switch to Gunner Seat

### How to Customize Flight Controls (`Game.ini`)
Go to:
`%localappdata%\Insurgency\Saved\Config\WindowsClient\`

Create or edit `Game.ini` and paste the following section (all 11 flight & auto-hover keys below support standard UE4 key names):

```ini
[/yisi/ah64/BP_AH64_Player.BP_AH64_Player_C]
KeyEngineUp=W
KeyEngineDown=S
KeyYawLeft=A
KeyYawRight=D
KeyRollLeft=Left
KeyRollRight=Right
KeyPitchUp=Down
KeyPitchDown=Up
KeyThrustUp=LeftShift
KeyThrustDown=Z
KeyAutoHover=LeftAlt
```

Save the file and set `Game.ini` to **Read-Only** so the game does not reset your bindings.
*(Note: Weapon firing, seat switching, TADS zoom, and FLIR toggling currently use the default keys listed above.)*

## Mutators & Server Configuration
Add the mutators to your map travel or server startup command line. For example:

```text
-mutators=EverywherePlayableHeli
```
or to spawn players directly in a flying Apache at round start:
```text
-mutators=SpawnInHelicopter,EverywherePlayableHeli
```

- **EverywherePlayableHeli**: Removes restricted areas and expands the playable airspace so you will not hit the "You will die in 10 seconds" out-of-bounds timer when flying high. You can configure the extra height and width in `Game.ini`.
- **SpawnInHelicopter**: Spawns a player in a flying AH-64 at the start of the round. It should be used together with `EverywherePlayableHeli`. To spawn the helicopter parked on the ground on standard maps, use the **CustomObjects** mod with the asset path below.

### Server `Game.ini` Configuration
```ini
[/yisi/Mutators/BP_EverywherePlayableHeli.BP_EverywherePlayableHeli_C]
fPAExtraHeight=100.000000
fPAExtraWidth=100.000000

[/yisi/Mutators/BP_SpawnInHelicopter.BP_SpawnInHelicopter_C]
fSpawnHeight=8000.000000
bRestrictToTeam=False
iHelicopterTeam=0
tPilotClassName=Commander
```
- `fPAExtraHeight` / `fPAExtraWidth`: Extra playable height and width for helicopter airspace.
- `fSpawnHeight`: Spawn altitude above the spawn zone (keep it high since the helicopter spawns airborne).
- `bRestrictToTeam`: Set to `True` to restrict spawning to one team (`iHelicopterTeam=0` for Security, `1` for Insurgents).
- `tPilotClassName`: Restricts airborne spawning to a specific class (remove this line to allow any class).

## Other Notes
- **Singleplayer / Local Admin Console Spawn**:
  `Summon BP_AH64_Player_C`
- **CustomObjects Mod Asset Path**:
  `Assets=BlueprintGeneratedClass'/yisi/ah64/BP_AH64_Player.BP_AH64_Player_C'`

## Installation (Editor Source)
1. Install the *Insurgency: Sandstorm* Mod Tools (`UE 4.27`).
2. Clone or copy this repository into `<SandstormEditor>/Insurgency/Mods/yisi`.
3. Open the project in the Unreal Editor to inspect or modify the Blueprints/materials, or cook with `RunUAT.bat CookUserMod`.

## Source Code
- GitHub: [Insurgency-Sandstorm-Flyable-AH64-Apache](https://github.com/yisi33124/Insurgency-Sandstorm-Flyable-AH64-Apache)

## Credits & Special Thanks
- Huge thanks to **[Moot1n](https://github.com/Moot1n)** for the open-source [Controllable Helicopter](https://github.com/Moot1n/Insurgency-Sandstorm-Controllable-Helicopter) (Blackhawk) project, which provided the core concepts, helicopter flight controls, and mutator framework that made this AH-64 Apache mod possible.
- Special thanks to **[Pyr4mus](https://mod.io/u/pyr4mus)** for the [ThermalScope](https://mod.io/g/insurgencysandstorm/m/thermalscope) mod, which provided valuable inspiration and technical insights for dynamic thermal imaging and cooling behavior.
