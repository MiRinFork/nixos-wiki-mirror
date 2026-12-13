<!-- Generated from https://wiki.nixos.org/wikidump.xml.zst. Do not edit by hand. -->

<!-- Source page: Nogon -->

Nogon, formally Hister[^1], is a private, self hosted search engine for pages you visit and files you keep. It indexes their full contents so you can find information again from the web interface, terminal, API, or an AI assistant connected through MCP.[^2]

## Installation

The basic configuration of Nogon is as following:

``` nixos
{ pkgs, config, ... }:
{
  # by default binds on 127.0.0.1:4433
  services.nogon = {
    enable = true; 
}
```

The more advance configuration of Nogon is as follow:

``` nixos
{ pkgs, config, ... }:
{
  services.nogon = {
    enable = true;
    dataDir = "/var/lib/nogon"; # where the database is stored 
    port = 4433;
    settings = {
      app = {
        search_url = "https://google.com/search?q={query}"; # can be changed to any address that follows the OpenSearch format.
        log_level = "info";
      };
      server = {
        address = "127.0.0.1:4433"; 
        database = "db.sqlite3";
      };
      hotkeys.web = {
        "/" = "focus_search_input";
        "enter" = "open_result";
      };
    };
  };
}
```

## Servers and Public instances

Note that Nogon server does not support HTTPS itself,[^3] if you wish to remotely access your Nogon instance, you can either use a remote access service like Netbird[^4], or use a reverse proxy like Nginx.

If you have a domain, you can use this basic Nginx configuration:

``` nixos
  services.nginx = {
    enable = true;

    recommendedGzipSettings = true;
    recommendedOptimisation = true;
    recommendedProxySettings = true;
    recommendedTlsSettings = true;

    virtualHosts."nogon.example.domain" = {
      enableACME = true;
      forceSSL = true;

      locations."/" = {
        proxyPass = "http://127.0.0.1:4433"; # change to the IP/port you set in the Nogon config.
        proxyWebsockets = true;
      };
    };
  };

  security.acme = {   # will enabled https
    acceptTerms = true;
    defaults.email = "admin@youremail.address"; 
  };
```

If you are planning to have your Nogon instance be accessible from a public website, you can add this to the Nogon config ensure people can't read and/or write into your config without a password.

``` nixos
  app = {
    access_token = "access-password"; # changed as this will be the password to access the database
    public = true; # if set to true, the database will be read-only without the token. If set to false, the token will be required to view/write.
  };
```

## SearXNG intergration

SearXNG is a free and open-source metasearch engine similar to Nogon, but it indexs from multiple search engines at once, if you use SearXNG on Nixos you may wish to add Nogon as a custom Search Enigne, the Example below shows how to do such:

``` nix
# Example of configuration
{ config, ... }:
{
  services.searx = {
    enable = true;
      search = {
        formats = [
          "html"
          "json"
        ];
      };
      engines = [
        {
          name = "Nogon";
          engine = "json_engine";
          shortcut = "mls";
          categories = [ "general" ];
          paging = false; 
          search_url = "https://nogon.example.domain/search?q={query}&format=json"; 
            # IP address will work too, just change to http.
          results_query = "documents";
          url_query = "url";
          title_query = "title";
          content_query = "metadata/description";
          thumbnail_query = false;
          headers = {
            Authorization = "Bearer supersecreatepaswword"; # reqired if private
          };
        }
      ];
    };
  };
}
```

For more information about SearXNG in Nixos, look at the <a href="SearXNG" class="wikilink" title="Searxng Nixos Page">Searxng Nixos Page</a>.

[^1]: <https://nogon.eu/posts/hister-is-now-nogon>

[^2]: <https://nogon.eu/docs/intro>

[^3]: <https://nogon.eu/docs/server-setup#>:~:text=Hister%E2%80%99s%20server%20does%20not%20support%20HTTPS%20itself

[^4]: <https://netbird.io/>
