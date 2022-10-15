# ![Icon](Images/crate-level.png) Level Crate

## Best Practices for Level Creation by SLZ Level Designer HappyGoCrazee
https://mod.io/g/bonelab/r/best-practices-for-level-creation

## Level Tutorial Video Series
- Workflow Recommendations - https://www.youtube.com/watch?v=KDCtmDReKd4
- Blender Geometry and Colliders - https://www.youtube.com/watch?v=NkLFEwJbedA

### Totally new to level building?  Start here:
- Blender Primer - https://www.youtube.com/watch?v=DIz6pxvKsQ8 (The 3D software route)
- ProBuilder Primer - https://www.youtube.com/watch?v=7RRTnimMZqU (Build geo directly in Unity)

### A Level Creation Primer

Bonelab levels are a Unity Scene that contains the geometry, textures, lighting, reflection probes, light probes, triggers, events and other information like Spawnables Crate Placers.  Each level must contain at least one *Player Marker*.

_TODO: Note about needing to add the TagManager.asset into the ProjectSettings or have the SDK include Layer info by default_

### Creating a Single Scene Level Crate
1. Create a Unity Scene.
  - Add level geometry using the 3D software of choice.  Unity natively supports common model file formats, like .fbx and .obj that are produced by Blender, Maya and others.  Unity also includes ProBuilder for designers who want to build directly in the Unity editor, though external 3D applications often offer greater flexiblity and fidelity. 
3. Create and position an Empty GameObject and add the [Player Marker](PlayerMarker) script to it.
4. Ensure the Materials that texture your level geometry use the `Universal Render Pipeline/Lit (PBR Workflow)` shader.
4. Select the project's Pallet in the Asset Warehouse window and click the `Add Crate` button.
5. Select the `LEVEL_CRATE` type from the dropdown menu.
6. Fill in the `Crate Title` field and select the Unity Scene for the `Scene Asset` field.
