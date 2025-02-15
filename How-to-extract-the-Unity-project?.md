If you want to add custom features like models, SFXs and UIs, it's useful to be able to simply modify the game like it was your project.

In this page, I will go over how to achieve such thing.

## How to Obtain the game
Of course, you need the game itself in order to extract the project. You can simply buy the game on Steam or obtain it through other ways. I'm not encouraging piracy. All you need to know is that you need the executable.

## How to Extract the Project
Here are every step needed to get the Unity project from the executable:
1. Download the Unity `2021.3.45f1`

The game's version could change in the future. An easy way to check the Unity version is to launch BepInEx. It should be written in the first few lines.

2. Download [AssetRipper](https://github.com/AssetRipper/AssetRipper)
3. Launch the program

If you have all the needed dependencies, a web page should open up.

4. Click `File` > `Open Folder`
5. Select the `*_Data` folder
6. Click `Export` > `Export All Files`
7. Click `Select Folder` and select an empty folder
8. Click `Export Unity Project`

This created two folders: `AuxiliaryFiles` and `ExportedProject`.

9. With Unity, open the folder `ExportedProject`
10. Open the new project

Just a head's up: this can take a while. Normally, only the first time should take as long (due to downloading missing libraries and stuff).

Admire this cat while you are waiting:

<img src="https://www.icegif.com/wp-content/uploads/2023/09/icegif-362.gif" width="50" height="50" />

11. Enjoy the project

Now that you have the Unity project, you can start using the game's assets or build your owns.

## Fixing the Project

When opening the project for the first time, you might came across errors with the project. Decompiling does not tend to make the most functional projects. However, it is possible to fix the project in order to make it work.

### Broken DLLs

If an issue like `Unloading broken assembly 'AnyDLLFile', this assembly can cause crashes in the runtime` came up, here is how you fix it:
1. Select the broken DLL
2. In the Inspector, change the OS to `Windows`
3. Click `Apply`

### Black Scene

This issue occurs, because the render pipeline is broken. Here is how you fix it:
1. Delete `Assets/Plugins/Unity.RenderPipelines.Universal.Runtime.dll`
2. Click `Windows` then `Package Manager`
3. Select the `Unity Registry`
4. Install `Universal RP`
5. Close and reopen the project