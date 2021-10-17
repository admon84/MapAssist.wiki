These are instructions to properly install all dependencies for D2RAssist.

# What you'll need
- Either the D2RAssist source code (to compile yourself) or a pre-built exe from the [releases page](https://github.com/OneXDeveloper/D2RAssist/releases).
- A copy of D2 LoD version 1.13c (we use this for the MH for D2R) with a CD key for it. Ability to play on battle.net not required.
- The ability to read this in its entirety.

# Step 1. Obtaining D2RA
Download the files from https://github.com/OneXDeveloper/D2RAssist/releases

You can compile more recent versions your self, but that is out of scope for this wiki page.

# Step 2. D2 LOD Setup for D2mapapi
The release comes with an exe for d2mapapi but you need a working copy of d2 lod to use it. There is several ways of getting a working copy.

1. Download from blizzard and downgrade to 1.13c
1. Download a 1.12 version and upgrade to 1.13c
1. Download a 1.13c version. This guide will only cover the download from blizard.

This guide will only cover option 1.

### Step 1. Install Diablo II LOD 1.13C (Downgrade from Blizzard website 1.14) -- Skip this if you have D2 LoD 1.13c installed.
Diablo 2: https://www.blizzard.com/download/confirmation?platform=windows&locale=en_US&product=d2

Diablo 2 LoD: https://www.blizzard.com/download/confirmation?platform=windows&locale=en_US&product=d2lod

Install Diablo 2 and Diablo 2 LOD to a directory.

Replace game.exe with: http://ftp.blizzard.com/pub/diablo2exp/patches/PC/game-lod.zip

Download the 1.13 patcher: http://ftp.blizzard.com/pub/diablo2exp/patches/PC/LODPatch_113c.exe

Once it is done patching it will launch Diablo II, close it and continue instructions. Diablo 2 will probably crash on modern systems, this is okay.

Install Project Diablo 2: https://storage.googleapis.com/project-diablo-2-website-public/installer/ProjectD2Installer.exe

Project Diablo 2 will be used to run the included MpqFixer to finalize the downgrade, if you don't do this step and are downgrading from 1.14 there will be data corruption when launching D2MapApi.

### Step 2. Test D2MapApi.
Go into the files you downloaded from https://github.com/OneXDeveloper/D2RAssist/releases

Inside should be a folder called D2MapApi.

Inside should be a few files. One will be called Run.bat. Right click Run.bat and edit.

Change `.\d2mapapi.exe "C:\Program Files (x86)\Diablo II"`.

For example my Diablo II is installed in .\d2mapapi.exe "G:\Games\Diablo II" So that’s what I change it to.

Save bat.

Double click it to run.

Should look like this if your d2 installation is the right version and you put the right path. If it doesn’t then that means your installation is not 1.13c or you pathed it wrong.

![Working d2mapapi](https://camo.githubusercontent.com/b101438e06adbcddc220a4fd9797ddfb418229a164d0cfe8597b5363cff3f6e9/68747470733a2f2f692e696d6775722e636f6d2f7a77366e5173772e706e67)

# Step 3. Running the Maphack
Run the D2RAssist.exe with D2MapApi open.

If it works an invisible window should open, and an overlay will pop up when you are in game outside of town with the in-game map turned on!