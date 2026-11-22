<!-- Generated from https://wiki.nixos.org/wikidump.xml.zst. Do not edit by hand. -->

<!-- Source page: Miniflux -->

[Miniflux](https://miniflux.app) is a minimalist and opinionated feed reader webapp written in Go.

## Setup

Following example configuration will setup Miniflux on your server, running it on <http://localhost:8080> with login credentials for user `admin` and password `password`.

``` nix
environment.etc."miniflux-secret".text = ''
ADMIN_USERNAME=admin
ADMIN_PASSWORD=password
'';

services.miniflux = {
  enable = true;
  adminCredentialsFile = "/etc/miniflux-secret";
};
```

## See also

- <a href="Tt-rss" class="wikilink" title="Tiny Tiny RSS">Tiny Tiny RSS</a>, a free and open source web-based news feed (RSS/Atom) reader and aggregator.
- <a href="FreshRSS" class="wikilink" title="FreshRSS">FreshRSS</a>, self-hosted RSS and Atom feed aggregator. Leighweight and multi-user support.

<a href="Category:Web_Applications" class="wikilink" title="Category:Web Applications">Category:Web Applications</a> <a href="Category:Server" class="wikilink" title="Category:Server">Category:Server</a>
