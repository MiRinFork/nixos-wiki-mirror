<!-- Generated from https://wiki.nixos.org/wikidump.xml.zst. Do not edit by hand. -->

<!-- Source page: Euro-Office -->

[Euro-Office](https://github.com/Euro-Office/) can be used as a standalone desktop editor or integrated web application to collaboratively edit documents, presentations, spreadsheets and even PDF files.

### Desktop editor

To install the desktop editor, add following line to your system configuration.

``` nix
environment.systemPackages = [ pkgs.euro-office-desktopeditors ];
```

After this, simply run `euro-office-desktopeditors`.

### Document server

Following snippet runs a Euro-Office-Documentserver instance on localhost. For integration into <a href="Nextcloud" class="wikilink" title="Nextcloud">Nextcloud</a>, see the <a href="Nextcloud#ONLYOFFICE" class="wikilink" title="corresponding section">corresponding section</a>.Note the example above leaks the secret into your nix store - you should review a <a href="Comparison_of_secret_managing_schemes" class="wikilink" title="secrets management approach">secrets management approach</a> and make sure you pick a unique secret.

### Troubleshooting

#### Crash when saving documents

On systems using standalone window managers, Euro-Office may crash when using Save or Save As with the following error:

``` text
 Could not load a pixbuf from /org/gtk/libgtk/icons/16x16/status/document-open-symbolic.symbolic.png.
This may indicate that pixbuf loaders or the mime database could not be found.
**
Gtk:ERROR:../gtk/gtkiconhelper.c:495:ensure_surface_for_gicon: assertion failed (error == NULL): Failed to load /org/gtk/libgtk/icons/16x16/status/image-missing.png: Couldn’t allocate memory for loading PNG (gdk-pixbuf-error-quark, 1)
Bail out! Gtk:ERROR:../gtk/gtkiconhelper.c:495:ensure_surface_for_gicon: assertion failed (error == NULL): Failed to load /org/gtk/libgtk/icons/16x16/status/image-missing.png: Couldn’t allocate memory for loading PNG (gdk-pixbuf-error-quark, 1)
```

As a workaround, enable the XDG Portal by adding the following to your system configuration:

``` nix
xdg.portal = {
  enable = true;
  extraPortals = [ pkgs.xdg-desktop-portal-gtk ];
  config.common.default = "gtk";
};
```

This workaround has been tested successfully with Euro-Office 9.3.5-2 using Awesome WM under X11.

### See also

- <a href="ONLYOFFICE" class="wikilink" title="ONLYOFFICE">ONLYOFFICE</a> and <a href="ONLYOFFICE_DocumentServer" class="wikilink" title="ONLYOFFICE DocumentServer">ONLYOFFICE DocumentServer</a>, the original suite which Euro-Office was forked of. Compared to Euro-Office, the licensing is more strict and the development of the applications less community-driven.
- <a href="Nextcloud#Collabora_Online" class="wikilink" title="Collabora Online">Collabora Online</a>, part of the Nextcloud web-based office suite, based on a LibreOffice engine.
- <a href="LibreOffice" class="wikilink" title="LibreOffice">LibreOffice</a>, a multi-platform office suite. It consists of programs for word processing (Writer); creating and editing spreadsheets (Calc), slideshows (Impress), diagrams and drawings (Draw); working with databases (Base); and composing mathematical formulae (Math).

<a href="Category:Web_Applications" class="wikilink" title="Category:Web Applications">Category:Web Applications</a> <a href="Category:Applications" class="wikilink" title="Category:Applications">Category:Applications</a>
