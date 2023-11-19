First thing to do after [installing and downloading](https://github.com/reuteras/dfirws) is to start a sandbox. Select between **dfirws.wsb** that runs without network connection or if you need network access you can start **network_dfirws.wsb**. When the sandbox is running you shoud see a screen looking like:
 
![screen](https://github.com/reuteras/dfirws/assets/449846/64631b2f-a702-46bd-b301-989b83e157d3)

If you like to access a local version of this wiki click on *dfirws wiki*. If you like to use the [[Jupyter notebooks]] to investigate files click on *jupyter*.

Links to some of the installed tools can be found if open the folder *dfirws* on the desktop. (**Help wanted:** If you have any suggestions on how to make it easier to find the tools please create an [issue](https://github.com/reuteras/dfirws/issues)).

Tools are generally found under *C:\Tools* if they don't require a setup. Installed tools are installed in their default location (*C:\Program files* in most cases). Python based tools are in virtual environments under *C:\venv*. Git repositories are stored under *C:\git*.

## Security

Personally I wouldn't run malware in a Windows sandbox. I prefer to do that in a virtual machine. Even if there are tools included in the sandbox for running and debugging malware I wouldn't recommend that you use them in that way.