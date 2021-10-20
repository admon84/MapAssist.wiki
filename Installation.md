These are instructions to properly install all dependencies for D2RAssist.

# What you'll need
- Download the source code and compile D2RAssist yourself (instructions coming soon) from the [releases page](https://github.com/OneXDeveloper/D2RAssist/releases).
- A copy of D2 LoD version 1.13c (we use this for the MH for D2R) with a CD key for it. Ability to play on battle.net not required.
- The ability to read this in its entirety.

# Step 1. Obtaining D2RA
### Download and install Visual Studio 2019 Community. 

https://visualstudio.microsoft.com/thank-you-downloading-visual-studio/?sku=Community 
You will need the C# workload
 
Clone the D2RAssist GitHub repository and then open a project by following these steps: 

### 1. Go to the GitHub repository for D2RAssist and copy the Clone link in the ‘Main’ branch.

![](https://i.imgur.com/DvjF0vH.png)


### 2. Open Visual Studio 2019.


### 3. At the start window, select ‘Clone a repository’. 

![](https://i.imgur.com/Ld3UXsk.png)


### 4. Paste the github Clone link that you got from the D2RAssist repository and click ‘Clone’.

![](https://i.imgur.com/olg6FYP.png)


### 5. Make sure the ‘Solution Explorer’ tab is selected in the window on the right and double click the D2RAssist.sln solution file.

![](https://i.imgur.com/0NxGTRi.png)


### 6. At the top of the screen you’ll see Debug -> Any CPU -> Start.

![](https://i.imgur.com/LOQDIMC.png)


### Change the two dropdowns from ‘Debug’ to ‘Release’ and ‘Any CPU’ to ‘x64’.

![](https://i.imgur.com/GO8O235.png)


### 7. You can now click Start, or use the hotkey CTRL+SHIFT+B to compile and build the code. You should see the output window with results and the directory that the compiled Build was pushed to. Your D2RAssist.exe will be in that folder ready to run.

![](https://i.imgur.com/jE2Yror.png) 


. 
. 
. 
. 
. 




### If you receive an error upon build that references Newtonsoft.dll you need to restore NuGet packages. 
### On the right side of your screen in the Solutions Explorer, right-click ‘References’ and choose ‘Manage NuGet Packages’.
![](https://i.imgur.com/qkX82y4.png)

# Step 2. D2 LOD Setup for D2mapapi

Download D2 and D2LOD + Patch1.13c from the internet. Make sure you have ready CD-Keys to install the games. If you have purchased D2 and LOD from blizzard online before, go here for your CD-keys. 
If you can’t download it for whatever reasons follow the instructions on downloading the official package from blizzard and downgrade it to 1.13c with the instructions down below.

1. Install D2 from that zip
1. Install D2 LOD from the zip
1. Run the LODPatch_113c from the zip

# Step 3. Test D2MapApi.
Go into the files you downloaded from https://github.com/OneXDeveloper/D2RAssist/releases

Inside should be a folder called D2MapApi.

Inside should be a few files. One will be called Run.bat. Right click Run.bat and edit.

Change `.\d2mapapi.exe "C:\Program Files (x86)\Diablo II"`.

For example my Diablo II is installed in .\d2mapapi.exe "G:\Games\Diablo II" So that’s what I change it to.

Save bat.

Double click it to run.

Should look like this if your d2 installation is the right version and you put the right path. If it doesn’t then that means your installation is not 1.13c or you pathed it wrong.

![Working d2mapapi](https://camo.githubusercontent.com/b101438e06adbcddc220a4fd9797ddfb418229a164d0cfe8597b5363cff3f6e9/68747470733a2f2f692e696d6775722e636f6d2f7a77366e5173772e706e67)

# Step 4. Running the Maphack
Run the D2RAssist.exe with D2MapApi open.

If it works an invisible window should open, and an overlay will pop up when you are **in game outside of town with the in-game map turned on**!

Congrats 👏


# Additional Guides
### How to downgrade from Blizzard website 1.14 to 1.13c.
### **Skip this step if you have D2 LoD 1.13c installed from URL above**

Diablo 2: https://www.blizzard.com/download/confirmation?platform=windows&locale=en_US&product=d2

Diablo 2 LoD: https://www.blizzard.com/download/confirmation?platform=windows&locale=en_US&product=d2lod

Install Diablo 2 and Diablo 2 LOD to a directory.

Replace game.exe with: http://ftp.blizzard.com/pub/diablo2exp/patches/PC/game-lod.zip

Download the 1.13 patcher: http://ftp.blizzard.com/pub/diablo2exp/patches/PC/LODPatch_113c.exe

Once it is done patching it will launch Diablo II, close it and continue instructions. Diablo 2 will probably crash on modern systems, this is okay.

Install Project Diablo 2: https://storage.googleapis.com/project-diablo-2-website-public/installer/ProjectD2Installer.exe

Project Diablo 2 will be used to run the included MpqFixer to finalize the downgrade, if you don't do this step and are downgrading from 1.14 there will be data corruption when launching D2MapApi.


# Frequently Asked Questions

Q. **Will I get banned?**

A. No guarantees to anything in life. Especially with stuff like this. Use it at your own discretion


Q. **Is it safe?**

A. How this thing works in layman terms, is that it is giving you an overlay map(imagine the program sticking a live hand drawn transparency on your monitor right corner every 50ms) by reading your CLASSIC D2/LOD game file and matching it with your D2R game file. Nothing is written or injected to your actual D2R game.


### Q. **Does this work online or offline?**
A. Both


### Q. **Do I need D2 and D2 LOD?**
A. Yes


### Q. **Do I need real CD-Keys?**

A. However you install the D2/LOD games, doesn’t matter, as long as they get installed.


### Q. **Any Viruses?**

A. Go scan the source codes. This is open source, if you downloaded from other sources no one can be certain.


### Q. **Does it work? Is it officially working?**

A. There wouldn’t be an active community in discord if it weren’t


### Q. **So many things about D2/LOD 1.13c. I want maphack for D2R not classic D2**.

A. This MH is for D2R. For it to work, you need the game files for D2/LOD 1.13c. Simple