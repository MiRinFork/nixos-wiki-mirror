<!-- Generated from https://wiki.nixos.org/wikidump.xml.zst. Do not edit by hand. -->

<!-- Source page: Taskwarrior -->

[Taskwarrior](https://taskwarrior.org/) is an open-source, cross platform time and task management tool, used to keep track of and handle tasks. It uses a command-line interface, there are also graphical user interface wrappers (nixpkgs: vit) and a tool for reviews (nixpkgks: tasksh) available.

## Installation

Taskwarrior can be installed as package from nixpkgs:

- Taskwarrior (Version 2.6.2): taskwarrior
- Taskwarrior (Version 3.X): taskwarrior3

## Configuration

There are no configuration options in NixOS.

## Sync Server

### Version 2 of Taskwarrior

see <a href="Taskserver" class="wikilink" title="Taskserver">Taskserver</a>

### Version 3 of Taskwarrior

use [taskchampion](https://search.nixos.org/options?channel=unstable&query=services.taskchampion-sync-server)

see [1](https://taskwarrior.org/docs/upgrade-3/)

### Manage sync credentials with sops-nix and home-manager

``` nixos
sops.secrets."taskwarrior_credentials" = { };
programs.taskwarrior = {
  enable = true;
  package = pkgs.taskwarrior3;
  extraConfig = ''
    include ${config.sops.secrets.taskwarrior_credentials.path}
  '';
};
```

and in your sops-nix secrets file add:

``` yaml
taskwarrior_credentials: |
    sync.server.url=https://taskchampion.example.com/
    sync.server.client_id=a2c1fa14-c43a-4a07-b5bf-cbeb01b1239b
    sync.encryption_secret=veryverysecret
```

<a href="Category:Applications" class="wikilink" title="Category:Applications">Category:Applications</a>
