<!-- Generated from https://wiki.nixos.org/wikidump.xml.zst. Do not edit by hand. -->

<!-- Source page: Home Manager/zh -->

<languages/> [Home Manager](https://github.com/nix-community/home-manager) 是一个利用 Nix 软件包管理器来管理用户环境的系统。换句话说，通过 Home Manager，你可以：

- 以声明式方式在用户配置（user profile）中安装软件，而无需使用 nix-env
- 管理用户主目录下的配置文件（即“点文件”，dotfiles）

Home Manager 提供了众多的[配置选项](https://nix-community.github.io/home-manager/options.xhtml)，初看之下可能会让人感到眼花缭乱；但归根结底，这些选项大多只是用于创建各类配置文件，或是以类似于 nix-env 的方式安装软件。

<span id="Configuration"></span>

## 配置

Home Manager 既可以在 `~/.config/home-manager/home.nix` 中配置，也可以作为模块在 `configuration.nix` 中进行配置。

<span id="Installation_as_a_user"></span>

### 以用户身份安装

请遵循 [官方指南](https://nix-community.github.io/home-manager/installation/standalone.html)

您的配置存储在 `~/.config/home-manager/home.nix` 中。每次修改该文件后，请重新运行 `home-manager switch`，以使更改生效。

为了正常工作，Home Manager 需要在你的 Shell 中加载 `~/.nix-profile/etc/profile.d/hm-session-vars.sh`。最便捷的方法是让 Home Manager 接管你的整个 Shell 配置，例如通过设置 `programs.bash.enable = true;` 或 `programs.zsh.enable = true;` 来实现。但这种方式意味着你的整个 `.bashrc` 都将由 Home Manager 管理：你此前在 `.bashrc` 中积累多年的自定义配置，必须迁移到 Home Manager 的相应选项中，这可能需要花费一些时间。若想快速完成迁移，一种变通方案是将原有的 `.bashrc` 移至其他位置，并在 Home Manager 中通过 `source` 命令将其引入：

``` nix
{ pkgs, ...}: {
  programs.bash = {
    enable = true;
    bashrcExtra = ''
      . ~/oldbashrc
    '';
  };
}
```

<span id="Usage_as_a_NixOS_module"></span>

### 作为 NixOS 模块使用

这是一个可供使用的 NixOS 模块模板：

``` nix
{ config, pkgs, ... }:
let
  home-manager = builtins.fetchTarball "https://github.com/nix-community/home-manager/archive/master.tar.gz";
in
{
  imports = [
    (import "${home-manager}/nixos")
  ];

  home-manager.users.my_username = {
    /* The home.stateVersion option does not have a default and must be set */
    home.stateVersion = "18.09";
    /* Here goes the rest of your home-manager config, e.g. home.packages = [ pkgs.foo ]; */
  };
}
```

既可以直接将其整合进 `/etc/nixos/configuration.nix`，也可以将其放入一个独立文件，并在 `configuration.nix` 中通过 `imports = [ ./thefile.nix ]` 进行导入。

每当您更改 Home Manager 配置时，都必须重新运行 `nixos-rebuild switch`。采用这种方式，若要更改非特权用户的配置，则需要以 root 用户身份执行命令。

<span id="Usage_as_a_NixOS_module_in_a_Flake"></span>

### 在 Flake 中作为 NixOS 模块使用

以下是将 Home Manager 通过 <a href="Special:MyLanguage/Flakes" class="wikilink" title="flake">flake</a> 作为模块添加到您系统中的基本框架：

``` nix
{
  inputs = {
    nixpkgs.url = "https://channels.nixos.org/nixos-26.05/nixexprs.tar.zst";
    home-manager = {
      url = "github:nix-community/home-manager/release-26.05";
      inputs.nixpkgs.follows = "nixpkgs";
    };
  };
  outputs = { self, nixpkgs, home-manager, ... } @ inputs:
    {
      nixosConfigurations.<HOSTNAME> = nixpkgs.lib.nixosSystem { # replace <HOSTNAME> with your actual hostname
        system = "x86_64-linux";
        modules = [
          ./configuration.nix
          home-manager.nixosModules.default
          {
            home-manager = {
              useGlobalPkgs = true;
              useUserPackages = true;
              extraSpecialArgs = { inherit inputs; }; #If you want access to inputs in your home.nix
              users.<USERNAME> = ./home.nix; # replace <USERNAME> with your actual username
            };
          }
        ];
      };
    };
}
```

这是 `./home.nix` 中 Home Manager 配置的示例

``` nix
{ config, pkgs, ... }:

{
  # This value determines the Home Manager release that your
  # configuration is compatible with. This helps avoid breakage
  # when a new Home Manager release introduces backwards
  # incompatible changes.
  #
  # You can update Home Manager without changing this value. See
  # the Home Manager release notes for a list of state version
  # changes in each release.
  home.stateVersion = "24.11";
}
```

当然，您可能希望在里面存放比状态版本更多的内容，但状态版本（stateVersion）是必需的。

与通过“用户配置”（User config）进行设置相比，这种方式的不足之处在于，它需要进行完整的系统重建；由于 Home Manager 配置属于整个系统的一部分，因此必须以 root 用户（或至少是受信任的用户）身份进行构建。

<span id="Usage"></span>

## 用法

<span id="Using_Home_Manager_to_install_package_declaratively"></span>

### 使用 Home Manager 以声明式方式安装软件包

由于其命令式的本质，`nix-env` 存在一些有问题的行为。例如，在通过 `nix-env -i jdk8` 安装了 Java 8 之后，执行 `nix-env --upgrade` 会将 Java 升级到版本 10 ——尽管我们最初明确指定要安装的是 Java 8。

使用 Home Manager 安装软件可以避免这个问题：

``` nix
{ pkgs, ...}: {
  home.packages = [ pkgs.jdk8 ];
}
```

对于 Home Manager 而言，仅通过 `home.packages` 安装软件（而完全不去管理配置文件）是一种完全合理的用法。

<span id="Usage_on_non-NixOS_Linux"></span>

### 在非 NixOS 的 Linux 系统上的使用

Home Manager 提供了一个选项，可以自动设置某些环境变量，从而简化在非 NixOS Linux 系统上使用通过 Nix 安装的软件（例如修复本地问题、配置 XDG_DATA_DIRS 等）：

``` nix
{ pkgs, ...}: {
  targets.genericLinux.enable = true;
}
```

<span id="Managing_your_dotfiles"></span>

### 管理您的配置文件

Home Manager 提供了配置许多常用工具的选项。例如，添加以下内容：

``` nix
  programs.git = {
    enable = true;
    settings = {
      user = {
        name = "my_git_username";
        email = "my_git_username@gmail.com";
      };
    };
  };
```

将使 Home Manager 为您生成一个 `.config/git/config` 文件。

即使对于那些 Home Manager 未提供配置选项的程序，您也可以利用它来直接管理您的配置文件，例如：

``` nix
  xdg.configFile."i3blocks/config".source = ./i3blocks.conf;
  home.file.".gdbinit".text = ''
      set auto-load safe-path /nix/store
  '';
```

这将创建符号链接 `$XDG_CONFIG_HOME/i3blocks/config` 和 `~/.gdbinit`。

您可以在[这里](https://nix-community.github.io/home-manager/options.xhtml)查看 Home Manager 中所有可用选项的完整列表

<span id="Examples"></span>

### 示例

- [Yurii Rashkovskii 的 home.nix](https://github.com/yrashk/nix-home/blob/master/home.nix)
- [bsima 的配置](https://git.sr.ht/~ben/config)
- [drupol 的配置（包含 Flakes）](https://github.com/drupol/nixos-x260)

## FAQ

<span id="I_cannot_set_GNOME_or_Gtk_themes_via_Home_Manager"></span>

### 我无法通过 Home Manager 设置 GNOME 或 Gtk 主题

如果在 NixOS 上遇到 [关于 或 的错误](https://nix-community.github.io/home-manager/index.xhtml#_why_do_i_get_an_error_message_about_literal_ca_desrt_dconf_literal_or_literal_dconf_service_literal)，请添加

``` nix
programs.dconf.enable = true;
```

到您的系统配置中。

<span id="Installed_apps_don’t_show_up_in_Ubuntu&#039;s/GNOME&#039;s_&quot;Show_Applications&quot;"></span>

### 已安装的应用程序未在 Ubuntu/GNOME 的“显示应用程序”中出现

请参考此处的一些变通方案：https://github.com/nix-community/home-manager/issues/1439。

<span id="Workaround_with_home_on_tmpfs_and_standalone_installation"></span>

### 采用 `home on tmpfs` 的变通方案及独立安装

对于以独立模式（standalone）安装 Home Manager 且使用了 home-on-tmpfs 的用户，重启后可能会遇到无法加载配置的问题；这是因为家目录顶层的符号链接在系统启动时被自动清理了。您需要确保 `/home/`<user>`/.nix-profile` 存在，因为在系统启动时，独立安装模式下的 Home Manager 不会自动创建该符号链接。

如果您的家目录位于 tmpfs 上，一种可行的变通方案是手动编写 `activationScripts` 来创建指向该目录的链接：

``` nix
  system.activationScripts = {
    # workaround with tmpfs as home and home-manager, since it not preserve
    # ~/.nix-profile symlink after reboot.
    profile-init.text =
      ''
        ln -sfn /home/${user}/.local/state/nix/profiles/profile /home/${user}/.nix-profile
      '';
  };
```

在这种情况下，其他文件也可能需要手动创建符号链接。

<span id="Templates"></span>

## 模板

- <https://github.com/juspay/nix-dev-home> 一款 Home Manager 模板，为基于 Nix 的开发提供实用的工具与配置。

<span id="Alternatives"></span>

## 替代品

- <a href="Special:MyLanguage/Wrappers_vs._Dotfiles" class="wikilink" title="包装脚本 vs 点文件">包装脚本 vs 点文件</a> 展示了如何使用（针对特定用户的）包装脚本来替代用户主目录中的“点文件”
- [wrapper-manager](https://github.com/viperML/wrapper-manager)：基于上述理念，利用模块系统实现的一种工具

<span id="See_also"></span>

## 另见

- 本视频以一台刚安装好、处于最小化配置状态的 NixOS（KDE Plasma 版本）系统为例，介绍了 2021 年时使用 Home Manager 的基础知识：[Wil T 制作的“NixOS 安装指南”（Home Manager 相关部分从 27:22 开始）](http://enia.cc/r/wilt-nixos-install-home-manager)

<a href="Category:Software{{#translation:}}" class="wikilink" title="Category:Software{{#translation:}}">Category:Software{{#translation:}}</a> <a href="Category:Home_Manager{{#translation:}}" class="wikilink" title="Category:Home Manager{{#translation:}}">Category:Home Manager{{#translation:}}</a>
