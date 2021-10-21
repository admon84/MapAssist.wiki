# How to compile

We have rebranded since these photos were taken but the instructions are the same. Replace everything you see with D2RAssist with MapAssist.

### 1. Obtain the repository
Go to [the repository](https://github.com/misterokaygo/MapAssist)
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

-----

### If you receive an error upon build that references Newtonsoft.dll you need to restore NuGet packages.
### On the right side of your screen in the Solutions Explorer, right-click ‘References’ and choose ‘Manage NuGet Packages’.
![](https://i.imgur.com/qkX82y4.png)