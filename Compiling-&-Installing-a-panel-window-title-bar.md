#Compiling & Installing a panel/window title bar
In this section we'll add a panel/title bar to view desktops & focused window titles.

Let's get started.

### Obtaining the sources
Just like when we installed bspwm and sxhkd, we'll need to grab some source repositories.  Navigate to your top level source dir (ie /home/$USER/src) and execute the following commands:

```
git clone https://github.com/baskerville/sutils.git
git clone https://github.com/baskerville/xtitle.git
git clone https://github.com/LemonBoy/bar.git
```

Let's build sutils first.

```
cd sutils
make && sudo make install
```

Next build xtitle.  Remember to navigate back to /home/$USER/src.
```
cd xtitle
make && sudo make install
```

Finally, build the lemon bar.  Again, navigate back to /home/$USER/src first.
```
cd bar
make && sudo make install
```

### Configuration
Next up, let's configure the bar and place them in an appropriate place.
For local user binaries, I typically create /home/$USER/bin.  However, you're free to stick these anywhere in your current execution path.

If you use /home/$USER/bin, you'll likely need to add that path to your $PATH environment variable.

To do this, simply add the following in your .bashrc or .zshrc or /etc/profile or /etc/zprofile.
```
PATH=$PATH:/home/$USER/bin
```
I would replace $USER with your actual userid in this instance, to be on the safe side.

Now let's copy the necessary files to your /home/$USER/bin dir.
Execute the following from your top level src dir, /home/$USER/src/
```
cp bspwm/examples/panel/* ~/bin
```
The panel should now be installed and configured

###Modifying bspwmrc to execute your panel
Now we need to tell bspwmrc to execute & load our panel on startup.  We'll also need to tell bspwm to kill the panel when we exit, otherwise sometimes the panel process can linger.  If you restart bspwm without killing panel, sometimes it doesn't show back up.

Add the following to /home/$USER/.config/bspwm/bspwmrc, just after the '#! /bin/sh' line:
```
PANEL_FIFO=/tmp/panel-fifo
PANEL_HEIGHT=24
PANEL_FONT_FAMILY="-*-terminus-medium-r-normal-*-12-*-*-*-c-*-*-1"
export PANEL_FIFO PANEL_HEIGHT PANEL_FONT_FAMILY
```

While still editing the /home/$USER/.config/bspwm/bspwmrc file, add the following at the END of the file:
```
~/bin/panel &
```
This is assuming you placed panel in your /home/$USER/bin directory, if you placed it somewhere else, add the path to panel there.

Lastly, while still editing bspwmrc, let's add some appropriate titles to your desktop workspaces:
Modify the line that starts with:
```
bspc monitor -d I II....
```
And replace the roman numerals with appropriate titles.
ie "TERMINAL" "WEBBROWSER" "IRC", like so:
```
bspc monitor -d TERM WEB IRC GRAPHICS
```

Save the file and close it.

The last step we'll need to tell bspwm (actually sxhkd) to kill the panel when we exit bspwm.
Open up /home/$USER/.config/sxhkd/sxhkdrc in your favorite editor and modify the following line:
```
super + alt + Escape
        bspc quit
```
And make it:
```
super + alt + Escape
        killall panel && bspc quit
```

Save and close the file.

Exit bspwm via <meta>+<alt>+<esc> and log back in.  You should now see a panel back at the top.

