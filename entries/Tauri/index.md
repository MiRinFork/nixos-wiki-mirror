<!-- Generated from https://wiki.nixos.org/wikidump.xml.zst. Do not edit by hand. -->

<!-- Source page: Tauri -->

## Development environment with `nix-shell`

References

- <a href="Development_environment_with_nix-shell" class="wikilink" title="https://wiki.nixos.org/wiki/Development_environment_with_nix-shell"><span>https://wiki.nixos.org/wiki/Development_environment_with_nix-shell</span></a> (2025-01-23)
- <https://v2.tauri.app/start/prerequisites/> (2025-01-23)

``` nix
# Run with `nix-shell shell.nix`
{ pkgs ? import <nixpkgs> { } }:
pkgs.mkShell {
  nativeBuildInputs = with pkgs; [
    pkg-config
    wrapGAppsHook4
    cargo 
    cargo-tauri # Optional, Only needed if Tauri doesn't work through the traditional way.
    nodejs # Optional, this is for if you have a js frontend
    rustc # Needed for dev server (npm tauri dev)
    gst_all_1.gst-plugins-base # Optional, if you get `GStreamer element appsink not found. Please install it.`
  ];

  buildInputs = with pkgs; [
    librsvg
    webkitgtk_4_1
  ];

  shellHook = ''
    export XDG_DATA_DIRS="$GSETTINGS_SCHEMAS_PATH" # Needed on Wayland to report the correct display scale
  '';
}
```

## Building a Tauri app with `cargo-tauri.hook`

A distribution mechanism has been implemented for Tauri applications within Nixpkgs. Refer to the [`cargo-tauri.hook` Nixpkgs Documentation](https://nixos.org/manual/nixpkgs/unstable/#tauri-hook) for implementation details.

## Building a Tauri app with crane

The [crane-tauri](https://github.com/JPHutchins/crane-tauri) flake uses [crane](https://github.com/ipetkov/crane) to cache `cargoArtifacts`, so changes to your app source rebuild at near-incremental speed. Refer to the [source code repository](https://github.com/JPHutchins/crane-tauri) for implementation details and documentation.

<a href="Category:Development" class="wikilink" title="Category:Development">Category:Development</a>
