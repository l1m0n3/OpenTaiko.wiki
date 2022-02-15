First of all, download [BuildTools](https://aka.ms/vs/17/release/vs_BuildTools.exe) and execute **vs_BuildTools.exe**.

After **Visual Studio Installer** is installed and launched, click `Individual components` and type `4.6.1` in search box.  
Then check `.NET Framework 4.6.1 Targeting Pack` and click `Install` at the bottom right of the screen.

![image](https://user-images.githubusercontent.com/13360351/154077731-e4c5b880-4c2a-4216-80ae-784d68791377.png)

After the installation of the buildtools is completed, you need to get the **source code** of OpenTaiko.

You can get the source code from main page of the repository on GitHub (Click "Code" -> "Download ZIP"),  
**But it is highly recommended to install git and use `clone` command to download as it makes it easier to update to the latest commit.**

You can download git installer from [here](https://git-scm.com/download/win). Follow the instructions to install.  
**(Note: Do NOT select** `Use Git from Git Bash only` **option in the setup.)**

After git is installed, open up command prompt and run following commands.  
(Replace `{Path}` with the path of the destination folder where you want to download.)

```Shell
cd "{Path}" && git clone https://github.com/0auBSQ/OpenTaiko.git
```

Now you can finally build OpenTaiko!  
Open up `Developer Command Prompt for VS 2022` and run following command.
```Shell
msbuild "{Path of TJAPlayer3.sln in the source code folder}" /t:build -restore /p:Configuration=Release;Platform="x86"
```

That's all :D