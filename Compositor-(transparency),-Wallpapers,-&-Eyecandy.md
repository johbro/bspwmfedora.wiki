#Adding a compositor for true transparency and setting a Wallpaper. aka Eyecandy
Well we all want our window managers to look pretty.  Especially if we have to stare at it all day.
Let's add a compositor, compton, and customize our terminal, urxvt, to show some transparency.
We'll also go over how to add a wallpaper.

First we'll need to obtain a compositor, which in this case we'll use compton.

### Compiling & Installing compton
First we'll need to obtain the source & install some build requirements.
Navigate to your top level directory and let's pull the repo.
```
git clone https://github.com/chjj/compton.git
```

Next install the requirements (listed in compton/README.md).  We want to install all Build & Runtime dependencies.
Execute the following:
```
sudo dnf install libX11-devel libXcomposite-devel libXdamage-devel libXfixes-devel libXext-devel libXrender-devel libXrandr-devel libXinerama-devel libconfig-devel xorg-x11-utils mesa-libGL-devel pcre-devel dbus-devel asciidoc
```

I know, that's a decent list of requirements there, but a compositor can do some amazing things.

Once that's all installed, let's build & install compton.
Execute the following from your top level src dir, /home/$USER/src/

```
cd compton
make
make docs
sudo make install
```

Now let's add compton to your bspwmrc file in /home/$USER/.config/bspwm
Add the following line to the END of the file:
```
compton &
```

Compton should now be installed.  Now let's set a background & configure urxvt for some transparency.

### Setting a wallpaper

To set a wallpaper on boot, I recommend the program 'feh' which is an image viewer.

Execute the following to install it:
```
sudo dnf install feh
```

Now execute the following to set a wallpaper:
```
feh --bg-fill /path/to/wallpaper.png
```

To ensure a wallpaper is set on boot, add the feh command to your bspwmrc file in /home/$USER/.config/bspwm/.
I suggest adding it before the "compton &" line.  Call me whiskers, but I like the compositor to be the last thing invoked.  Make sure to add a '&' just after the command like so:
```
feh --bg-fill /path/to/wallpaper.png &
```

You should now have a nice wallpaper. 
PS the folks over on reddit at http://www.reddit.com/r/unixporn (safe for work) have some great wallpapers to choose from, if you're in the market for one.

### Configuring urxvt for true transparency
Ahh, now the fun eyecandy part.
Let's tell urxvt to be transparent.

We'll need to create a .Xresources file if you don't already have one.  So open/create the /home/$USER/.Xresources file and add the following contents:
```
URxvt.depth: 32
URxvt.background: [75]#000000
URxvt.foreground: #ffffff
URxvt.font: xft:terminus:size=10
URxvt.scrollBar: false
```

Save & Close the file.

Now add the following to your bspwmrc file to be on the safe side so it loads when bspwm loads.  I would place this somewhere above the 'compton &' line.
```
xrdb -merge .Xresources &
```

Save & close the file.

For reference, any future changes you make to urxvt in your .Xresources file, you can load those changes via that command without having to restart your X session.

Finally, exit bspwm and log back in.  Hit <meta>+<enter> and you should get a nice transparent terminal, showing your nice background.

