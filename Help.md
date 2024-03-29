### Install dependencies for ubuntu

This should work for anyone having trouble hunting down the dependencies for ubuntu

`sudo apt install libinih-dev meson scdoc python3-tk libsystemd-dev cmake libc6 libfontconfig1 libfreetype6 libgcc-s1 libstdc++6 zlib1g`

***


### If it changed your theme

Installations prior to March 28th could accidentally change your desktop colorscheme. This command can set it back to normal: `gsettings reset org.gnome.desktop.interface gtk-theme`


To fix it the right way, you can delete `~/.config/xdg-desktop-portal/portals.conf`, git pull, and run the install script again. Previously pikeru provided a new config, but now makes a copy of your current config and adds a line for the filepicker. That should prevent any side effects like changing your system theme.