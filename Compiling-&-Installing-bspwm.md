# Compiling & Installing bspwm from source
In this section we'll go over compiling and installing bspwm from source on Fedora 22.
### Build Requirements
First, in order to successfully build bspwm, we'll need to install some build requirements of the source code.
You can do this simply by running the following commands:
```
sudo dnf groupinstall "Development Tools"
sudo dnf install xcb-util-devel xcb-util-keysyms-devel xcb-util-wm-devel alsa-lib-devel dmenu rxvt-unicode terminus-fonts
```

### Obtaining the bspwm source
Now that the build requirements are out of the way, we'll need to obtain the bspwm source code.  When building things from source, it's a good practice to maintain a local source tree somewhere, for any and all sources you obtain.  Personally, I like to keep mine in /home/$USER/src.  You can create your src directory wherever you'd like, but keep your path in mind when following this documentation.

With all of that said, here are the commands to run to obtain bspwm:
```
mkdir src
cd src
git clone https://github.com/baskerville/bspwm.git
git clone https://github.com/baskerville/sxhkd.git
```
You should now have two directories, bspwm and sxhkd.
Now we are ready to build.

### Building bspwm & sxhkd
Building & installing bspwm & sxhkd is relatively simple, let's build bspwm first.

Execute the following commands to build bspwm:
```
cd bspwm
make && sudo make install
```

Now let's build sxhkd.  Navigate back to your top level src directory and execute the following commands:

```
cd sxhkd
make && sudo make install
```

bspwm and sxhkd should now be built and installed.  There's a few more steps we need to complete before you can actually bring up a bspwm environment though.  The next steps involve copying the bspwmrc and sxhkdrc file to the appropriate configuration directory for your user.

### Installation & Configuration of bspwm & sxhkd
In this step, we'll complete the final installation requirements to actually execute a bspwm environment.
We need to create a config directory for both bspwm and sxhkd inside of our /home/$USER/.config/ directory.  This location is also referred to $XDG_CONFIG_HOME in documentation/manpages.

Execute the following commands from the top level of your source tree, ie /home/$USER/src/:
```
mkdir -p ~/.config/bspwm ~/.config/sxhkd
cp bspwm/examples/bspwmrc ~/.config/bspwm/bspwmrc
chmod +x ~/.config/bspwm/bspwmrc
cp bspwm/examples/sxhkdrc ~/.config/sxhkd/sxhkdrc
```

Next we need to install the xsession files so that GDM will allow bspwm to be an environment choice at log-on.

Execute the following commands from the top level of your source tree, ie /home/$USER/src/:
```
sudo cp bspwm/contrib/freedesktop/bspwm-session /usr/bin/bspwm-session
sudo cp bspwm/contrib/freedesktop/bspwm.desktop /usr/share/xsessions
```

Now the installation should be complete.  Let's test our install in the next section.

### Running bspwm for the first time
Since we've built & installed bspwm, let's test it out before we begin configuring it.
Note the following key sequences and remember them before you read any further:
To exit bspwm:
```
<meta>-<alt>-<esc>
```
Where the meta key is 99 times out of 100 your "Windows" key on your keyboard.

Start a terminal (urxvt) in bspwm:
```
<meta>-<return>
```

Execute a command outside of a terminal in bspwm using dmenu (installed in our first step):
```
<meta>-<space>
```
dmenu will pop up at the top of the screen for you to execute a command, like firefox.
You obviously can execute a command from a terminal as well.

Now that you know some basic key commands while in bspwm, let's reboot and get into your new bspwm environment.

To make this as newbie friendly as possible, I suggest just restarting your computer.  Alternatively you can kill and restart GDM as well if you're going for an uptime record or something.
When your computer comes back up, or the GDM service restarts, click your username and then click the "gear" icon and select "bspwm".

You should now be in bspwm!
Right now it's very bland but should be functional.  Reference the above commands to execute a terminal, browser, and move around.

If you'd like to customize bspwm, add a panel, and a compositing manager.  Head over to the next section.



