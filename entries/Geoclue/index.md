<!-- Generated from https://wiki.nixos.org/wikidump.xml.zst. Do not edit by hand. -->

<!-- Source page: Geoclue -->

[Geoclue](https://gitlab.freedesktop.org/geoclue/geoclue) is a D-Bus geoinformation service. Geoclue can give you a location based on device GPS, a GPS of a device on your network, 3G modems, GeoIP, or WiFi.

Many of these may require additional setup, such as WiFi which once relied on <a href="mozillawiki:CloudServices/Location" class="wikilink" title="Mozilla Location Service">Mozilla Location Service</a>, but that service is now retired. It now currently uses [beaconDB](https://beacondb.net/) as the default provider. It can be changed through the `geoProviderUrl` option. Other options may be found under [services.geoclue2](https://search.nixos.org/options?query=services.geoclue2).

## Configuration

Example:
