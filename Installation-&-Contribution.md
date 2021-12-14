<h1 align="center">Contributing</h1>

The library is platform independent, and we support the three main computer
operating systems (Windows, MacOS, Linux). Anyone can contribute and if a
problem occurs, then you can always ask us for help with the installation.

In this document we will explain to you:
- How to set-up a working C# Editor.
- How to set-up all code dependencies.
- How to install the VTOL project.
- How to make changes to the repository.
- How to create a Pull Request to bring your changes into the project.

### Contributing Prerequisites

This game has been written in C# as a mod for Voxel Tycoon (made in Unity),
therefore, we expect every contributor to have C# and Voxel Tycoon installed on
their device before they can continue.

## Setting up a Code Editor

In order to contribute to this repository, you will need an editor which
supports writing code in C#. A couple of commonly used
[IDE](https://en.wikipedia.org/wiki/Integrated_development_environment)s are:

- [Microsoft Visual Studio](https://visualstudio.microsoft.com/downloads/)
- [Microsoft Visual Studio Code](https://code.visualstudio.com/download)
- [Jet Brains Rider](https://www.jetbrains.com/rider/)

However, for this project we will be using *Visual Studio (Community 2019)*
as proposed by the [Voxel Tycoon Tutorial](https://docs.voxeltycoon.xyz/guides/script-mods/creating-your-first-script-mod/).
Using a newer version won't give problems when writing code, however, it might
give problems when you try to help someone out in another version or editor.

In the installer, you will be asked to specify workloads. These are extra
components to help enhance development in a variety of different branches.
For this project you should select *.NET desktop development*. Within the
list of workloads there is also an option for *Game Development with Unity*,
however, we will not pick this one, since we will be using the Unity code
provided with the Voxel Tycoon installation.

After you select this component, then you can continue following the installer
and you will be done with the Visual Studio environment installation.

## Installing Dependencies

### Installing Git (required)

Git is our version control system and it is the main method required to make
modifications to the library and get them submitted into the project.

TODO: Write how to install Git.

### Voxel Tycoon (recommended)

Since this library is made as a mod for [Voxel Tycoon](https://voxeltycoon.xyz/),
we do expect all contributors to have a copy of the game which they can use for
testing purposes. If you do not own the game then you can buy it on
[Steam](https://store.steampowered.com/app/732050/Voxel_Tycoon/).

### GitHub Desktop (advised)

Since you are reading this you most likely have a GitHub account already.
So to help with uploading your changes we advise to make use of
[GitHub Desktop](https://desktop.github.com/), a Git GUI made by GitHub.

![Github Desktop Image](https://desktop.github.com/images/github-desktop-screenshot-windows.png)

## Installation VTOL

Once you have downloaded all the environments and required software, then you
can install the project. To do this you can either use the git console or use
the GitHub Desktop app. For the console approach you can follow the
[provided tutorial](https://help.github.com/en/github/creating-cloning-and-archiving-repositories/cloning-a-repository).
With GitHub desktop it is as easy as clicking in the top left **file** and then
**clone repository**. In this menu you can now see all the repositories which
you have access to on GitHub, from here you can select the
**Voxel Tycoon Open Library** repository and download it.

Next we need to setup a user variable to point to our Voxel Tycoon game.
The reason for this variable is so that all contributors can install Steam
or Voxel Tycoon in a different folder and still being able to contribute.
To add the variable you need to navigate to [the environmental variables](https://docs.oracle.com/en/database/oracle/machine-learning/oml4r/1.5.1/oread/creating-and-modifying-environment-variables-on-windows.html).
On Windows 10 this can be reached as follows:

1. Right click on the Windows icon in the bottom left of your task bar.
2. In this menu, select "System".
3. Within the system info, there will be an extra menu on the right,
   from this menu select the "Advanced system settings" text.
4. A new window will pop-up for the System properties,
   in here select the "Environment Variables..." button at the bottom.
5. This menu will have 2 areas: User variables and System variables.
   The first one is only for your account and the second one for everyone
   using this PC. We will add our variable to the user variant in the top
   by pressing the "New..." button.
6. The name of our variable will be `VoxelTycoonInstallationDir` and the value
   is the directory of your Voxel Tycoon game folder. The game folder is the one
   containing the `VoxelTycoon.exe` and the important `VoxelTycoon_Data` folder.
7. When that is all set, make sure to press **Ok** in all windows and that will
   automatically save your settings.

To test if the installation was a success, you can now open Visual Studio by
double click the **Voxel Tycoon Open Library.sln** solution inside your
downloaded project folder. If no errors pop up than the installation has been
successful!

From now on you can use GitHub Desktop or your favourite Git system to commit
new changes which you've made to your feature specific branch on GitHub.

## Making Changes to VTOL

TODO: Write how to make changes and mention harmony and other important libraries.

## Creating a Pull Request

TODO: Write how to make a PR for our project.