<!-- Generated from https://wiki.nixos.org/wikidump.xml.zst. Do not edit by hand. -->

<!-- Source page: USBGuard -->

**USBGuard** is a framework that protects your computer against rogue USB devices by allowing or blocking each device according to a policy.

## Installation

#### Shell

To try the `usbguard` command without installing it, for example to generate a policy:

``` console
$ nix-shell -p usbguard
```

#### System setup

Plug in every USB device you want to allow, then generate a policy:

``` console
$ usbguard generate-policy | sudo tee /etc/nixos/usbguard-rules.conf
```

Check that the file contains an `allow` line for each device you need, then add the following to your `configuration.nix`:

``` nix
services.usbguard = {
  enable = true;
  rules = builtins.readFile ./usbguard-rules.conf;
};
```

Apply the configuration with `sudo nixos-rebuild test` first. If a device you need is blocked, reboot to return to your previous configuration. Once everything works, run:

``` console
$ sudo nixos-rebuild switch
```

## Configuration

### Allowing a device temporarily

List blocked devices:

``` console
$ sudo usbguard list-devices --blocked
```

Each line starts with a number that identifies the device for this session. Allow the device using that number:

``` console
$ sudo usbguard allow-device 18
```

This does not add the device to your policy (i.e. does not become permanent).

### Allowing a device permanently

Rules set with are stored in the read-only Nix store, so `usbguard allow-device -p` cannot save them. Instead, add the device's rule to `usbguard-rules.conf` and rebuild.

## See also

- [USBGuard upstream documentation](https://usbguard.github.io/)
- [ArchWiki: USBGuard](https://wiki.archlinux.org/title/USBGuard)

<a href="Category:Security" class="wikilink" title="Category:Security">Category:Security</a>
