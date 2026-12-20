<!-- Generated from https://wiki.nixos.org/wikidump.xml.zst. Do not edit by hand. -->

<!-- Source page: Discord -->

Discord is an instant messaging and VoIP platform available through a web browser or desktop client.

## Installation

### Official clients

Nixpkgs provides all four of Discord's release channels: , , , and . Add any of these packages in or `users.users.`<name>`.packages`

### Unofficial clients

Nixpkgs provides several alternative Discord clients and modifications for the official desktop client.

**Legcord[^1]** is a lightweight alternative desktop client featuring built-in modding extensibility via Vencord and Equicord. Provided via .

**GoofCord[^2]** is a security oriented fork of Legcord. Provided via .

**OpenAsar[^3]** is an open-source alternative to Discord's `app.asar`.

The package is not a standalone client. Enable it by overriding the official Discord package:

**Vencord[^4]**, the cutest Discord client mod. Provided via . Standalone can be installed by overriding the official Discord package via `withVencord = true`:

``` nix
(discord.override {
  #withOpenASAR = true; # complementary
  withVencord = true;
})
```

**Vesktop[^5]** is a customizable and privacy friendly desktop app by the developers of Discord's cutest client mod. Provided via . Can be configured in <a href="Home_Manager" class="wikilink" title="Home Manager">Home Manager</a>:

**Equicord[^6]**, a Vencord fork with additional plugins. Provided via , or injected into the official Discord package via `withEquicord = true` (mutually exclusive with `withVencord` and `withMoonlight`):

``` nix
(discord.override {
  #withOpenASAR = true; # complementary
  withEquicord = true;
})
```

**Moonlight[^7]** is a Discord client mod focused on user and developer experience. Provided via , or injected into the official Discord package via `withMoonlight = true` (mutually exclusive with `withVencord` and `withEquicord`).

**Equibop[^8]**, a Vesktop fork by Equicord developers. Provided via .

**Dorion[^9]** is a lightweight Tauri-based Discord client supporting themes and plugins. Provided via .

**Dissent[^10]** is a simple, practical Discord client prioritizing speed over feature completeness. Provided via .

**Discordo[^11]** is a TUI Discord client provided via . *Development in progress, possible crashes and breaking changes.*

**Webcord[^12]** is a Discord and [Spacebar](https://spacebar.chat/) client implemented without using official Discord API. Provided via .

**Ripcord[^13]** is an unfree client for Discord and [Slack](https://slack.com/intl/) with a traditional compact interface for power users. Provided via .

### Declarative configuration

For declarative configuration of Discord clients, mods (Vencord, Equicord, etc.), plugins, and themes across NixOS, Home Manager, and nix-darwin, see the third-party [Nixcord](https://github.com/4evy/nixcord) module.

## Troubleshooting

### Wayland screen sharing

Discord supports Wayland screen sharing via PipeWire. To run Discord natively on Wayland, set `NIXOS_OZONE_WL=1` in your environment (see <a href="Wayland#Electron_and_Chromium" class="wikilink" title="Wayland#Electron and Chromium">Wayland#Electron and Chromium</a>).

### Notifications-related crash

Discord will crash if there is no compatible notification daemon running. This issue is only prevalent in custom desktop environments, such as <a href="Sway" class="wikilink" title="Sway">Sway</a> or <a href="Hyprland" class="wikilink" title="Hyprland">Hyprland</a>. Comprehensive documentation usually exists for most window managers/compositors and can be found on their respective wikis. Nixpkgs provides a few standalone notification daemons such as and . You may optionally use a notification daemon from a larger DE, such as , however it is unclear how effective these will be outside of their normal environment.

### Start-up crash

Occasionally, cached state in Discord's version directory can become corrupted and cause start-up crashes. Deleting `~/.config/discord/`<version> (replacing <version> with the installed Discord version) lets Discord recreate its local state and re-link its modules on the next launch.

### "Must be your lucky day"

Nixpkgs disables Discord's built-in updater by default (`disableUpdates = true`). If you disabled that option or manage `settings.json` read-only (for example via Home Manager), add both flags to `~/.config/discord/settings.json`:

### Text-to-Speech

TTS is enabled by default on Linux. To disable it via an override (or at runtime by setting `NIXOS_SPEECH=False`):

``` nix
(pkgs.discord.override {
  withTTS = false;
})
```

### Discord Rich Presence

The official Discord desktop client provides its own RPC server. Vesktop also includes built-in Rich Presence support, which can be enabled in its settings.[^14]

For Discord Web and third-party clients without built-in RPC support, provides an experimental implementation of Discord's RPC server.[^15]

A compatible client-side integration is also required, such as Vencord's WebRichPresence (arRPC) plugin.

Or add the following to your Home Manager configuration:

## References

<references />

<a href="Category:Applications" class="wikilink" title="Category:Applications">Category:Applications</a> <a href="Category:Gaming" class="wikilink" title="Category:Gaming">Category:Gaming</a>

[^1]: <https://github.com/Legcord/Legcord>

[^2]: <https://github.com/Milkshiift/GoofCord>

[^3]: <https://github.com/GooseMod/OpenAsar>

[^4]: <https://github.com/Vendicated/Vencord>

[^5]: <https://github.com/Vencord/Vesktop>

[^6]: <https://github.com/equicord/equicord>

[^7]: <https://moonlight-mod.github.io>

[^8]: <https://github.com/Equicord/equibop>

[^9]: <https://github.com/SpikeHD/Dorion>

[^10]: <https://github.com/diamondburned/dissent>

[^11]: <https://github.com/ayn2op/discordo>

[^12]: <https://github.com/SpacingBat3/WebCord>

[^13]: <https://cancel.fm/ripcord/>

[^14]: <https://github.com/Vencord/Vesktop/releases/tag/v1.6.9>

[^15]: <https://github.com/OpenAsar/arrpc>
