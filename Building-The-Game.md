## Important Note:

>***You'll need Momentum activated on your Steam account in order to be able to test features!  
Please reach out to Gocnak explaining why you'd like a key.***

---

# Table of Contents
[Cloning](#cloning)  
[Windows](#windows)  
[Linux](#linux)  
[Mac](#macos)  

---

# Cloning

Download [***GitHub Desktop***](https://desktop.github.com/), it will require a bit of setup, and may require an account.

Go to the [***main page***](https://github.com/momentum-mod/game) and click ***Clone or Download > Open in Desktop***:  

![](https://i.imgur.com/9lfscoe.png)

You should have cloned `master`, switch to the latest branch from the top (yours will look different):  

![](https://i.imgur.com/TpTM1yM.png)
 
Pick the appropriate branch name from the bottom section, it will begin with `origin/`,  
e.g. `mapping_wip` on the website corresponds to `origin/mapping_wip` in Desktop.

> ***Try looking in the game's [branches](https://github.com/momentum-mod/game/branches), whichever had an update most recently is likely the latest and greatest -- consider asking in the Discord though!***  

---

# Windows

Download Momentum Mod on Steam **(see the important note above).**

Download Visual Studio 2019. You may download [***here***](https://visualstudio.microsoft.com/thank-you-downloading-visual-studio/?sku=Community&rel=16) if you don't already have it.

Follow [this step on the Valve Dev Wiki](https://developer.valvesoftware.com/wiki/Source_SDK_2013#Unable_to_find_RegKey_for_.vcproj_files_in_solutions_.28Windows.29) to add a missing registry key to your computer.

Get a Git client like [***GitHub Desktop***](https://desktop.github.com/) and then clone this repository.

>***For the latest code, make sure to `git checkout develop` for the develop branch!***

Create an extra folder somewhere called `MomentumDev`, and copy all of the files from your Steam's `steamapps/common/Momentum Mod` directory into this folder.  
So for example, to get at client.dll, it should look like `MomentumDev/momentum/bin/client.dll`. 

Then delete the `momentum` folder inside of `MomentumDev`.

Edit the `creategameprojects.ps1` file to point the `$path` variable to the full path to `MomentumDev`.  
This script will create a symlink of your `mp/game/momentum` folder into the `MomentumDev` folder automatically for you, which allows you to test changes immediately and run the debugger from Visual Studio.

![Editing the PS1 File](https://i.imgur.com/5eKN1Sg.png)

Run `creategameprojects.bat` **as administrator**.

![CMD running the BAT file](https://i.imgur.com/NyNZ1FZ.png)

>_**NOTE: If you can't run it as administrator, start `cmd.exe` as Administrator, then change directory to the Git clone, and run it from cmd.exe.**_

Open `momentum.sln`, go start the pot of coffee, come back a minute later, and click Build...  

![Build menu](https://i.imgur.com/ZaAXcQe.png)

...then go finish the pot of coffee and pour yourself some.

Click *Debug*.  

![Debug menu](https://i.imgur.com/zg77UBb.png)

>***You can launch with no debugger attached by pressing `CTRL+F5` instead, but if a crash occurs no useful information can be gathered.***

>***NOTE: If you're a student, you can get [Resharper C++ from JetBrains](https://www.jetbrains.com/resharper-cpp/) and have a lot of development headaches remedied.***

---

# Linux

Install the following dependencies:
```
sudo apt-get install build-essential gcc-multilib g++-multilib
```

Git clone this repository: https://github.com/ValveSoftware/steam-runtime

Go into its directory and run `./setup_chroot.sh --i386`.

Download Momentum Mod on Steam **(see the important note above).**

Clone this repository wherever you'd like.

>***For the latest stable development code, make sure to `git checkout develop`!***

Create an extra folder somewhere called `MomentumDev`, and copy all of the files from your Steam's `steamapps/common/Momentum Mod` directory into this folder.  
So for example, to get at the game's binaries, it should look like `MomentumDev/momentum/bin`. 

Now, delete the `momentum` folder inside `MomentumDev`.

Symlink the `mp/game/momentum/` folder from your git clone over to this `MomentumDev` folder, so that the binaries you end up compiling automatically copy over.

To compile the game, run the following commands in the `mp/src/` directory of your clone:
```
./creategameprojects  
sudo schroot --chroot steamrt_scout_i386 -- make -f games.mak
```

Make sure Steam is open, and you should be able to run `./hl2.sh -game momentum` in the `MomentumDev` folder to launch the game.

>***Unfortunate note: Developing on Linux is going to be a chore, and is best reserved for Windows.  
If we ever convert the project to CMake, this unfortunate note will go away, but blame VPC for not generating any good Linux development files for the time being.***

---

# macOS

macOS is kind of terrible for developers who aren't making iOS apps.

- Install macOS 10.14 or higher.
- Install Xcode 9.4.1 or older (newer versions won't work as 32bit support is dropped in Xcode 10).
- Install command-line tools bundled with Xcode.
- Run `./creategameprojects`
- Build the target "all"
- Set up symbolic links as described in the Linux section.

The game should no be startle via the following command. 

```./hl2.sh -game momentum -console +developer 2```
 