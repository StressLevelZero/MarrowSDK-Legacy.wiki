# MarrowSDK
Welcome to the MarrowSDK Wiki.  This is a (soon to be) public resource containing usage documentation for the MarrowSDK.

## How to create a Mod
- [Requirements](#requirements)
- [Project Setup](#project-setup)
- [Creating a Pallet / Crates](PalletsAndCrates)
  - [Spawnable Crate](Spawnables)
  - [Avatar Crate](Avatars)
  - [Level Crate](Levels)
- [GameObject Workflow](GameObjectWorkflow)
- [Pallet Packing / Mod Installation](BuildPallet)
- [SplineJoint](SplineJoint)

Requirements
---
* Unity Version `2021.3.5f1`
* Universal Render Pipeline (URP) Version `12.1.7` or higher
  * Only URP compatible shaders will render properly
* Basic Unity Knowledge

Project Setup
---
1. [Download](https://unity3d.com/get-unity/download/archive) Unity `2021.3.5f1`  The [Unity Hub](https://unity3d.com/get-unity/download) is recommended to help manage different versions of Unity and multiple projects.
2. When installing Unity `2021.3.5f1`, be sure to include the following modules: Under Platforms, select *Android Build Support* and it's sub-items, *Android SDK & NDK Tools* and the *OpenJDK*.  Lower down the list, add *Windows Build Support (IL2CPP)*.

![Image](./Images/UnityProjectModules/android_platform.png) ![Image](./Images/UnityProjectModules/windows_platform.png)

3. Create a new `3D (URP)` project for your mod.  If this step is skipped, you can add the URP later, see Appendix A.
4. **If building for Quest 2**, select `File → Build Settings → Android → Switch Platform`
5. Import the three required Packages using the Package Manager
   1. Window → Package Manager.  In the upper-left corner, Select `+` → `Add package from git URL...` for each of the following links:
   2. `https://github.com/StressLevelZero/Custom-RenderPipelineCore.git`
   3. `https://github.com/StressLevelZero/Custom-URP.git#Bonelab`
   4. `https://github.com/StressLevelZero/MarrowSDK.git`
   5. Note that the MarrowSDK can be re-imported as needed in order to update it.
6. Once installed, select `Stress Level Zero → Void Tools → Validate Project Settings`  
7. In the Validation window, click the `Fix All` button.
   * If you encounter issues after building a mod, verify that the rendering mode is set properly: Edit → Project Settings → Player → XR Settings → Set "Stereo Rendering Mode" to "Single Pass Instanced" for Windows builds. **(If building for Quest, set to "Single Pass", not Instanced)**

## License
MarrowSDK [License](License)

## Appendix A
Install `Universal RP 12.1.7` or higher from the Package Manager
   1. Window → Package Manager
   2. Search "Universal" and install the package named `Universal RP`
   3. Create the Universal Render Pipeline Asset
      1. Select `Assets → Create → Rendering → Universal Render Pipeline → Pipeline Asset`
   4. Add the URP Asset to the project settings
      1. `Edit → Project Settings → Graphics`
      2. Add the asset to the `Scriptable Render Pipeline Settings` field
   * For more details on using URP, check the [Unity Docs](https://docs.unity3d.com/Packages/com.unity.render-pipelines.universal@7.6/manual/InstallURPIntoAProject.html)
