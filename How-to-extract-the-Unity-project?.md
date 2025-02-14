If you want to add custom features like models, SFXs and UIs, it's useful to be able to simply modify the game like it was your project.

In this page, I will go over how to achieve such thing.

## How to Obtain the game
Of course, you need the game itself in order to extract the project. You can simply buy the game on Steam or obtain it through other ways. I'm not encouraging piracy. All you need to know is that you need the executable.

## How to Extract the project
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