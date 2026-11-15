<!-- Generated from https://wiki.nixos.org/wikidump.xml.zst. Do not edit by hand. -->

<!-- Source page: Bolt-launcher -->

## Note for RS3 users

The RuneScape 3 client needs OpenSSL 1.1 and GTK 2. Both are end of life and no longer in current Nixpkgs, and OpenSSL 1.1 no longer receives security fixes. Only enable this if you play RS3.

More info [here](https://github.com/NixOS/nixpkgs/pull/531289) and [here](https://github.com/NixOS/nixpkgs/pull/581786).

### NixOS 26.05

On nixos-26.05, the `enableRS3` option still works:

### nixos-unstable and NixOS 26.11 or later

`enableRS3` has been removed. Instead, take only the two end-of-life libraries from nixos-26.05 and add them with `extraPkgs`. Bolt itself stays up to date with your system.
