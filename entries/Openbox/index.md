<!-- Generated from https://wiki.nixos.org/wikidump.xml.zst. Do not edit by hand. -->

<!-- Source page: Openbox -->

Openbox is a minimalistic, highly configurable, next generation window manager with extensive standards support.[^1]

If you wish to install Openbox, a config like will will due:

``` nix
( config, ...):
{
  services.xserver.
    enable = true; # enables the x server
    displayManager.lightdm.enable = true; # a login manager
    windowManager.openbox.enable = true; # openbox itself
  };
}
```

This will leave you with the default Openbox configuration. If you don't already have a configuration, you may need to copy the default to home directory, the template files should be in `/etc/xdg/openbox`, however, if not, you can manually copy the files by running this command: `cp "$(nix-build '`<nixpkgs>`' -A openbox --no-out-link)/etc/xdg/openbox/"* ~/.config/openbox/`

For more information, you may want to refer to the [arch wiki](https://wiki.archlinux.org/title/Openbox) or the [official documentation](https://openbox.org/help/Contents) to better setup Openbox!

[^1]: <https://openbox.org/>
