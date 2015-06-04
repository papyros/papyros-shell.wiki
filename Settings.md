There are many settings for Papyros shell. Currently, the only way to change them is by editing the configuration files, but some settings will eventually be exposed through a Settings app.

Settings will be pulled from `~/.config/papyros-shell`, defaulting to global values defined in `/etc/xdg/papyros-shell`. The available groups and settings, as well as their default values, is as follows:

    [appshelf]
    pinnedApps=<GNOME Dictionary>
    transparentShelf=true

    [desktop]
    accentColor=teal
    backgroundUrl=<Papyros wallpaper>