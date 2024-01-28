There are a couple of ways to configure and customize **dfirws**.

- Change settings in the *dfirws.wsb* file. Enable copy/paste, enable printing etc. You can also mount more folders.
- Change installed programs in *setup/config.txt*. You can also change configuration file for [Sysmon](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon).
- Change shortcuts on the desktop or run your own **PowerShell** command on startup by changing *local/customize.ps1*.
- Create your own version of *.bashrc*, *.zshrc*, *.zcompdump* and *Microsoft.PowerShell_profile.ps1* by copying the *<name>.default* file under the *.\local* directory, i.e. **Copy-Item .\local\Microsoft.PowerShell_profile.ps1.default .\local\Microsoft.PowerShell_profile.ps1**

To install a program for the current session you can use **dfirws-install.ps1**. In the image below the command **dfirws-install.ps1** is used to install [Obsidian](https://obsidian.md/).

![dfirws-install](images/custom.png)
