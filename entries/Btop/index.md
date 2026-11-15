<!-- Generated from https://wiki.nixos.org/wikidump.xml.zst. Do not edit by hand. -->

<!-- Source page: Btop -->

[btop](https://github.com/aristocratos/btop) is a very popular system monitor application, it is the third iteration of the program which initially started as [bashtop](https://github.com/aristocratos/bashtop) before [bpytop](https://github.com/aristocratos/bpytop) before finally btop. It is currently written in C++.

When using btop on any system with binaries in the Nix store the processes show the full hash which can clutter the screen, there exist patches which you can apply to btop to trim the paths and improve readability. You can find one such example created by [NotAShelf](https://github.com/NotAShelf/nyxexprs/blob/main/pkgs/btop/patches/normalize_processes.patch). For information on how to apply it to your system read <a href="Overlays#Adding_patches" class="wikilink" title="Overlays#Adding_patches">Overlays#Adding_patches</a>.

<a href="Category:System_Monitor" class="wikilink" title="Category:System Monitor">Category:System Monitor</a> <a href="Category:TUI_Applications" class="wikilink" title="Category:TUI Applications">Category:TUI Applications</a>
