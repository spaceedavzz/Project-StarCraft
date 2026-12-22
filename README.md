# Project StarCraft

**Project StarCraft** brings a fully reusable super heavy launch system to Kerbal Space Program 1.12.x: the **StarCraft**
ship, the **Super Massive** booster and the **Gigazilla** tower that catches it. Fly it from the first hops to Block 3.

![A StarCraft Crewed standing on the surface after landing](images/MedalTVKerbalSpaceProgram20261221170942532.png)
(photo from Project StarCraft build 21c by Bob Kerman Soyuz)

**[Download on SpaceDock](https://spacedock.info/mod/4874)** · [GitHub releases](https://github.com/spaceedavzz/Project-StarCraft/releases) · [Changelog](CHANGELOG.md) · [Discord](https://discord.gg/H83VexZ78R)

**2.0 is a very big update, and many of the new parts have had little or no flight testing yet.** Found a bug? Please open an
issue on [GitHub](https://github.com/spaceedavzz/Project-StarCraft/issues) with a screenshot and your `KSP.log`.

## What's inside

**Three generations of the StarCraft**

| | Ship | Booster | Engines |
|---|---|---|---|
| Block 1 | SV-1: PEZ nose | BV-1 | Pterodactyl EV-2 |
| Block 2 | SV-2: PEZ, Tanker, Cargo and Crewed noses | BV-2 with a hot staging ring | Pterodactyl EV-2 |
| Block 3 | SV-3: PEZ, Tanker, Cargo and Crewed noses | BV-3 | Pterodactyl EV-3 |

- Every ship has its own tank, heat shield and four flaps for belly-flop reentries
- Every booster has 33 engines, with 33 / 13 / 5 / 3 engine modes for the landing burn, and its own grid fins with
  lattice aerodynamics

**The early prototypes**

- StarJumper, the little hopper that started it all
- Suborbital Core: eleven prototypes in one part, from SP1 to SP15, with their own nose and steel flaps
- Pterodactyl EV-1, the engine that flew them
- The Comically Heavy Mass Simulation Cube

**Payloads and crew**

- **PEZ:** up to 8 Globelink satellites, or Globelink Dummies for test flights, pushed out one by one through the slot
- **Cargo:** barn doors, a deployment rail and a payload adapter (0.625 to 2.5 m)
- **Tanker:** all propellant, plus a Fuel Transfer Coupler for ship-to-ship refuelling
- **Crewed:** 10 Kerbals on two decks, a full IVA with working screens, an EVA hatch, and a nose cap that opens over a
  docking well

**The Gigazilla tower**

- Stack it as tall as you want, with sections of adjustable size and a launch mount with retracting clamps
- Close the arms, even from the ship's menu, and catch the booster by its pins

## Requirements

**Required:** ModuleManager, B9PartSwitch, HarmonyKSP, CryoTanks, Community Resource Pack, Waterfall (engine plumes and
sound)

**Recommended:** TexturesUnlimited (shiny steel), ASET Props + RasterPropMonitor (screens in the Crewed IVA)

**Optional:** Breaking Ground (DLC), FreeIva, Benjee10 Shared Assets, HullCam VDS Continued, kOS, VAB Organizer,
Community Category Kit, Firefly

**You don't need the Breaking Ground DLC.** The mod checks for it by itself. With it, the PEZ rack and the cargo rail are
robotic pistons. Without it, both parts stay fixed and only the released payload moves.

## Installation

1. Delete the old `GameData/KAESA/StarCraft` folder, if you have one.
2. Copy the archive's `GameData` folder into your KSP folder.

**Updating?** Part names have not changed, so your crafts still load. Some attach nodes moved in 1.1.0, so on crafts made
with 1.0 (or with KAESA StarCraft) take the ship, the grid fins and the flaps off in the VAB and attach them again. Check
your Gigazilla towers before flying too: the carriage works differently now.

## Getting started

All the parts are in the **KAESA** filter in the VAB (with Community Category Kit), or search for "StarCraft",
"Super Massive" or "Pterodactyl". Parts of one generation go together: an SV-3 ship uses the SV-3 noses and flaps.

**Build the booster**
1. Place a **Super Massive** core (BV-1, BV-2 or BV-3).
2. Attach its engine cluster to the bottom node and the grid fins to their nodes.
3. On top: the **BV-2 Hot Staging Ring** on a BV-2. On a BV-1, use a decoupler; the BV-3 needs nothing.

**Build the ship**
1. Put a **StarCraft Main Tank** on top of the booster and a nose on top of the tank.
2. Add the forward flaps to the nose and the aft flaps to the tank, from the same generation.
3. Add the Pterodactyl engines: three sea-level ones on the middle nodes, then the vacuum ones around them.

**Fly**
- The booster's engine modes are in its part menu and action groups: *Engines: 33 / 13 / 5 / 3* and *Next engine mode*.
  Land on 13, then 5, then 3.
- The flaps steer with SAS, MechJeb or your keys, like any control surface.
- **PEZ:** open the PEZ door, then *Release next Globelink*, or turn on *Auto release*. Hang the Globelinks by their top
  node, with the long side parallel to the door: the rack's menu says when they are lined up.
- **Cargo rail:** open the cargo doors and run the sled out (without the DLC: *Slide the payload out*).
- **Catch:** build the tower on the Gigazilla base, set the stack on the launch mount, and use *Close arms* when the
  booster comes back between the arms.

## Problems?

- **Grey or missing plumes, no engine sound:** install Waterfall.
- **The steel looks flat and dull:** install TexturesUnlimited.
- **Blank screens in the Crewed IVA:** install ASET Props and RasterPropMonitor.
- **Parts show up twice:** an old copy is left in GameData. Delete `GameData/KAESA/StarCraft` and install again.
- **Anything else:** open an [issue](https://github.com/spaceedavzz/Project-StarCraft/issues) with your `KSP.log`, or ask
  on [Discord](https://discord.gg/H83VexZ78R).

### Known issues

- **SV-3 Crewed nose:** the interior may stay visible through the hull after leaving IVA. This may be a conflict with **JSI
  Advanced Transparent Pods** (not confirmed yet), so using both together is not recommended for now.

What changed in each version is in the [changelog](CHANGELOG.md).

## Credits

- **KAESA:** design, direction, review and testing.
- **Bob Kerman Soyuz**, who came up with the Tanker, Cargo and Crewed concepts and helped us find a lot of bugs, and all
  our testers on the Kerbal Space Program Discord.
- **Made with AI assistance:** models, plugin code and configs were written with Claude (Anthropic), directed and
  reviewed by KAESA, with testing by KAESA and the testers.
- Built from public SpaceX and NASA references. Some of the layout follows KAESA StarCraft 1.0, which used reference
  measurements from the Starship Expansion Project (SEP). No SEP files are included.
- Not affiliated with SpaceX or NASA.

## License

Plugin code: [MIT](LICENSE.txt). Everything else: [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/).
