### Install dependencies for ubuntu

`sudo apt install libinih-dev meson scdoc python3-tk libsystemd-dev cmake libc6 libfontconfig1 libfreetype6 libgcc-s1 libstdc++6 zlib1g`

***


### If it messes with your theme

A user said installing pikeru changed his theme but this fixed it:

`gsettings reset org.gnome.desktop.interface gtk-theme`