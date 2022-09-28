# Marrow Mod Structure: Pallets and Crates

Each Marrow mod is a separate Unity project that is structured into a single Pallet that can contain one or many Crates of various types.  Each mod should contain only one Pallet, but Pallets can refer to the contents of other Pallets through dependencies.  It is recommended to create a Pallet as the first step when beginning a new mod project.

## <img align="left" width="32" height="32" src="./Images/pallet.png" /> Pallets 

To create a Pallet:
1. Select `Assets → New Pallet`

![Image](Images/create_pallet.png)

2. Fill out the `Pallet Title` and `Pallet Author` fields and select `Create`.
3. The Pallet will appear in the MarrowSDK `Asset Warehouse` (Select `Stress Level Zero` -> `Void Tools` -> `Asset Warehouse` if the Asset Warehouse is not visible.)

## <img align="left" width="32" height="32" src="./Images/crate.png" /> Crates

Each Crate holds a single object of a specific type: 
- **Spawnable**: A weapon, an enemy NPC, a destructible box, etc.
- **Avatar**: A properly rigged player model that changes the appearence, strength and size of the player.
- **Level**: The Unity Scene containing the geometry, materials, sounds, lighting, triggers and events that comprise the environment.

To create a Crate:

![Image](Images/create_crate.png)

1. Select the `Pallet` in the Asset Warehouse window.  
2. In the Unity Inspector for the Pallet, click the `Add Crate` button.  
3. In the "Create Crate" window that appears, set the `Crate Type` to the type of item you want to create using the pulldown menu (See: [Types of Crates](#types-of-crates) for more information), then set the `Asset Reference` to the appropriate prefab (Avatar or Spawnable types) or Unity scene file (Level type).
4. The `Crate Title` will auto-fill with suggested information but can be renamed, if desired. 
5. Click `Create`

## Types of Crates
- <img align="left" width="32" height="32" src="./Images/crate-ball.png" /> [Spawnable Crate](Spawnables)

- <img align="left" width="32" height="32" src="./Images/crate-avatar.png" /> [Avatar Crate](Avatars) 

- <img align="left" width="32" height="32" src="./Images/crate-level.png" /> [Level Crate](Levels) 
