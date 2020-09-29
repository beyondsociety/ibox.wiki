## **How to setup Windows Subsystem for Linux** 
In order to use Windows Subsystem for Linux, you will need to have Windows 10 installed. Unfortunately, older versions of Windows don't support WSL, which means you will have to update to Windows 10 to use it. If you don't want to use Windows 10, then there are other options for setting up a Linux build environment for Ibox.

There are multiple steps on how to setup WSL on Windows 10, so instead of listing them step-by-step, I will instead point you to the Microsoft web page that shows you how to setup [WSL](https://docs.microsoft.com/en-us/windows/wsl/install-win10).

Once you have installed and setup WSL, the next step in the build environment is to checkout the repository and then build the tools needed to create Ibox from source. 

If you want to run Ibox in WSL, you need to either install a X Window manager like **Xming** or you will need to pass **``-curses``** or **``-nographic``** to your emulator of choosing to get around the **Could not initialize SDL(No available video device)** error. The X Window manager program must be running in Windows before you run the build script, otherwise it will fail. You will also need to setup the virtual display in WSL by typing **``export DISPLAY=:0``** on the command line.  