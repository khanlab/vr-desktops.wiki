The machine(s) are on the `ROBARTS` domain and can be accessed by using your Robarts login and password.
_Currently, the desktops are only available to connect via wifi and a few extra steps are needed._

## Logging on

If this is the first time you are logging onto the machine, you will have to first connect to the local
account to enable the wifi, before you can connect with your Robarts account. 

1. On the login screen (you may need to select `Other User`), you can login to the local account by entering
`khanlab-vr<X>/khanlab-vr<X>`,
where `<X>` is the machine number you are trying to logon to.
2. Connect to `uwosecure-v2`. You may be prompted to enter your UWO login and password to connect
3. In the start menu, select `Switch User` to bring yourself back to the login screen.
4. Select `Other User` again, and this time login with your Robarts login (`ROBARTS/<User>`) and password
5. You may need to connect to the wifi again.

Once you have logged in once, your account information will be cached in the computer. The next time you login,
you can do so right away with your Robarts account.

## Common Scripts and Shortcuts
Scripts accessible to all users can be found under `C:/Shared` on the respective machines. This includes the 
programs required to run the VR and to access Graham. To run scripts, you can double-click on the `.bat` file

### ViveVR
The folder found at `C:/Shared/ViveVR` contains shortcuts to the programs needed to run the VR system.

### Graham

To access Graham on the shared machines, the following open source apps, which are a minimal port of SSHFS, are used:

1. WinSFP: https://github.com/winfsp/winfsp 
1. SSHFS-Win: https://github.com/winfsp/sshfs-win

In `C:/Shared/Graham`, you will find 2 scripts that are meant to mimic the shell scripts on CBS:
* `graham.bat` - Mounts the home directory of the user (asks for Graham login and password) to `Z:`
* `graham_umount.bat` - Unmounts the Graham mount

_Note: A command prompt window currently remains open even after the directory has been mounted_