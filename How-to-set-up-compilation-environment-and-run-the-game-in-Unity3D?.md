### Required Software and Programs
- **Unity3D Engine**. The version number must match that of the repository’s game version number, and it will update from time to time.
- **Git**. Usually newest version.
- **Microsoft Visual Studio 2015 Community Edition** (can be obtained when installing Unity3D) if compiling on Windows or
- **MonoDevelop** ( Also included in Unity3D installation as an extension) if compiling on Mac.

### Steps
Assuming the project is being built on Windows with Visual Studio (Mac and MonoDevelop are similar):

1. Clone the repository to a folder in the file system using Git.
2. Install Unity3D, using the installer downloaded from Unity3D website with version matches that of the repository’s version number. When the option of installing Microsoft Visual Studio available, check that and install.
    * If Microsoft Visual Studio is already available on the machine, installation of both MonoDevelop and Visual Studio can be developed. Instead, follow the instructions on the following websites:  
https://msdn.microsoft.com/en-CA/library/dn940025.aspx  
https://docs.unity3d.com/Manual/VisualStudioIntegration.html
3. Run Unity3D, register an account if needed.
4. Click “Open” on top right of Unity3D, navigate to the folder that contains the repository folder, and choose repository folder as Unity3D project folder. For instance, suppose the repository’s path is `C:\Unity\Projects\PictureMatching`, then navigate to `C:\Unity\Projects\`, then choose PictureMatching as the project folder.
5. In Unity3D Asset Store within Editor, look for "Unity Test Tools" by Unity Technologies, and import this asset.
6. Wait until Unity3D finishes first time compilation, then try to run the game in Unity Editor.
7. If the game’s start screen shows up with no errors, the installation is successful and the project is ready to be edited.
8. In Unity Editor, verify that Visual Studio on PC / MonoDevelop on Mac is chosen to be the default editor and debugger by double clicking on any script under the Scripts\ folder of the project. If Visual Studio/MonoDevelop loads with the script, the game is ready to be debugged.
