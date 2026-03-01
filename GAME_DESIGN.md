# Pirate Game - Design Document

## Vision
A **multiplayer first-person naval ship fighting game** set in a pirate world.
Players crew and battle ships against each other on the open sea.

---

## Core Gameplay Loop
1. Players spawn on their ship
2. Players crew their ship — manning cannons, steering the helm, adjusting sails
3. Ships engage each other in naval combat
4. Players can also fight on foot (boarding enemy ships)
5. Last ship standing wins

---

## Key Systems to Build

### Ship System
- Drivable ship actor (player steers from helm)
- Sail system (affects speed/direction)
- Ship health / hull damage
- Ship sinking mechanic
- Multiple cannon mounts on each side (broadside)
- Players physically walk around the ship while it moves

### Cannon System
- Interactable cannon stations (player walks up and presses E to man a cannon)
- Cannonball projectile (arc trajectory, physics-based)
- Cannon reload mechanic
- Damage to ship hull and players

### Multiplayer
- Unreal Engine built-in networking (replication)
- Teams: each team owns one ship
- Player count per ship: TBD (start with 2v2 or 4v4)
- Game mode: last ship floating wins

### Player (FPS)
- Walk around the ship deck in first person
- Man cannons (interactable)
- Take the helm (interactable)
- Sword combat for boarding (melee, extend existing weapon system)
- Pistol/musket combat (extend existing ShooterWeapon system)
- Fall off ship / swim / drown mechanic

### UI
- Compass / heading indicator
- Ship health bar (visible to all crewmates)
- Cannon aim reticle (when manning a cannon)
- Player health bar

---

## Existing Codebase (What's Already There)

| System | Class | Notes |
|---|---|---|
| Base FPS character | `APirateGameCharacter` | First person camera, move/look/jump input |
| Shooter character | `AShooterCharacter` | Health, weapon inventory, respawn, team ID |
| Weapon base | `AShooterWeapon` | Projectile firing, ammo, full-auto/semi, recoil |
| Projectile | `AShooterProjectile` | Base projectile |
| Weapon pickup | `AShooterPickup` | Pickup actors |
| Weapon holder interface | `IShooterWeaponHolder` | Decouples weapon logic from character |
| AI NPC | `AShooterNPC` + `AShooterAIController` | Enemy AI with StateTree |
| NPC Spawner | `AShooterNPCSpawner` | Spawns AI enemies |
| Game Mode | `AShooterGameMode` | Base shooter game mode |
| Player Controller | `AShooterPlayerController` | Shooter player controller |
| UI | `UShooterUI`, `UShooterBulletCounterUI` | HUD widgets |
| Horror variant | `Variant_Horror/` | Separate variant, probably not used for pirate mode |
| Camera Manager | `APirateGameCameraManager` | Custom camera manager |

---

## Tech Stack
- **Engine:** Unreal Engine 5.7
- **Language:** C++ with Blueprints
- **Networking:** Unreal built-in replication
- **AI:** StateTree (already set up for shooter NPCs)
- **Plugins:** ModelingToolsEditorMode, StateTree, GameplayStateTree

---

## Suggested Development Order
1. **Ship actor** — static mesh, helm interaction, basic movement
2. **Cannon system** — interactable cannon, cannonball projectile with arc
3. **Ship health & sinking** — hull damage, sinking animation/logic
4. **Multiplayer foundation** — replicate ship movement, player positions, damage
5. **FPS on ship** — player walks on moving ship correctly
6. **Game mode** — teams, win condition, respawn logic
7. **Boarding** — melee combat, grappling hooks (stretch goal)
8. **Polish** — ocean, weather, sounds, VFX

---

## Open Questions / TBD
- How many players per ship?
- Is there a PvE mode (skeleton crew NPCs)?
- Is there a single persistent world or round-based matches?
- First person only or allow third person option?
