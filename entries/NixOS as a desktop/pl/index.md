<!-- Generated from https://wiki.nixos.org/wikidump.xml.zst. Do not edit by hand. -->

<!-- Source page: NixOS as a desktop/pl -->

<languages/> <a href="NixOS" class="wikilink" title="NixOS">NixOS</a> to wszechstronny system operacyjny, który sprawdza się w wielu różnych zastosowaniach. Niniejsza strona jest przeznaczona dla użytkowników, którzy chcą korzystać z NixOS jako swojego głównego środowiska pracy – zarówno na fizycznym sprzęcie, jak i w ramach maszyny wirtualnej. Ponadto osoby planujące wdrożenie systemu NixOS w środowiskach <a href="NixOS_friendly_hosters" class="wikilink" title="chmurowych">chmurowych</a> lub na specjalistycznej infrastrukturze serwerowej mogą potraktować przedstawione tu koncepcje i praktyki jako punkt wyjścia; stanowią one użyteczny fundament do pracy w ramach szerszego <a href="Nix_ecosystem" class="wikilink" title="ekosystemu Nix">ekosystemu Nix</a>.

<span id="Installation"></span>

## Instalacja

Aby rozpocząć, zapoznaj się z <a href="NixOS_Installation_Guide" class="wikilink" title="NixOS Installation Guide">NixOS Installation Guide</a>. Pamiętaj, że w przypadku instalacji systemu z interfejsem graficznym warto zapewnić co najmniej 30 GiB wolnego miejsca na dysku. Pozwoli to na zainstalowanie <a href=":Category:Desktop_environment" class="wikilink" title="środowisk graficznych">środowisk graficznych</a>, <a href=":Category:Web_Browser" class="wikilink" title="przeglądarek internetowych">przeglądarek internetowych</a> oraz innych <a href=":Category:Applications" class="wikilink" title="aplikacji graficznych">aplikacji graficznych</a>, typowych dla codziennego użytkowania. 15 GiB może wystarczyć jedynie w przypadku bardzo okrojonej konfiguracji.

<span id="Managing_your_configuration"></span>

## Zarządzanie konfiguracją

Jak opisano w sekcji <a href="Overview_of_the_NixOS_Linux_distribution#Declarative_Configuration" class="wikilink" title="Overview of the NixOS Linux distribution#Declarative Configuration">Overview of the NixOS Linux distribution#Declarative Configuration</a>, NixOS został zaprojektowany z myślą o konfiguracji deklaratywnej. Oznacza to, że cała konfiguracja systemu – w tym zainstalowane pakiety, usługi systemowe, parametry jądra oraz konta użytkowników – jest określona w plikach konfiguracyjnych, zazwyczaj w pliku `/etc/nixos/configuration.nix`. Ustawienia te można następnie wprowadzać w sposób powtarzalny na różnych maszynach.

Proces zarządzania konfiguracją został opisany w .

<span id="System_Configuration"></span>

### Konfiguracja Systemu

<div lang="en" dir="ltr" class="mw-content-ltr">

</div>

Główny plik konfiguracyjny, `/etc/nixos/configuration.nix`, określa ustawienia dla całego systemu. Obejmuje to m.in. włączanie usług, zarządzanie użytkownikami systemowymi, konfigurację sprzętu oraz definiowanie zainstalowanych pakietów. Zmiany wprowadza się za pomocą:

<div lang="en" dir="ltr" class="mw-content-ltr">

``` console
# nixos-rebuild switch
```

</div>

<span id="User_configuration_with_Home_Manager"></span>

### Konfiguracja użytkownika za pomocą Home Manager

Do zarządzania konfiguracjami poszczególnych użytkowników – takimi jak preferencje aplikacji, narzędzia wiersza poleceń czy pliki konfiguracyjne (tzw. dotfiles) – <a href="Home_Manager" class="wikilink" title="Home Manager">Home Manager</a> oferuje wygodne, deklaratywne podejście. Pozwala on użytkownikom określić, jakie programy mają zostać zainstalowane i w jaki sposób powinny zostać skonfigurowane, bez konieczności uwzględniania tych ustawień w ogólnosystemowym pliku [configuration.nix](https://nixos.org/manual/nixos/stable/#sec-changing-config).

Home Manager może być używany niezależnie od konfiguracji systemu i współpracuje zarówno z tradycyjnymi konfiguracjami, jak i nowszymi rozwiązaniami opartymi na mechanizmie <a href="Flakes" class="wikilink" title="Flakes">Flakes</a>.

<span id="With_Flakes"></span>

### Z Flakes

Dla użytkowników poszukujących bardziej uporządkowanego i powtarzalnego sposobu zarządzania konfiguracjami systemu NixOS, coraz większą popularność w społeczności zyskuje mechanizm <a href="Flakes" class="wikilink" title="Flakes">Flakes</a>. Choć wprowadza on pewne nowe koncepcje w porównaniu z tradycyjnymi metodami pracy, wielu użytkowników uważa go za wygodne i przejrzyste podejście do zarządzania konfiguracjami systemu oraz środowisk programistycznych.

Więcej informacji na temat rozpoczęcia używania <a href="Flakes" class="wikilink" title="Flakes">Flakes</a> można znaleźć w sekcji <a href="NixOS_system_configuration#Defining_NixOS_as_a_flake" class="wikilink" title="NixOS system configuration#Defining NixOS as a flake">NixOS system configuration#Defining NixOS as a flake</a>.

<span id="Beyond_initial_setup"></span>

## Po początkowej konfiguracji

Gdy podstawowa instalacja systemu NixOS zostanie ukończona i będzie działać poprawnie, możesz dalej dostosowywać swój system, korzystając z szeregu opcjonalnych konfiguracji przygotowanych z myślą o użytkowaniu na komputerze stacjonarnym. Listę zalecanych wstępnych konfiguracji systemu znajdziesz w sekcji <a href="NixOS_Installation_Guide#NixOS_configuration" class="wikilink" title="NixOS Installation Guide#NixOS configuration">NixOS Installation Guide#NixOS configuration</a>.

Do typowych obszarów konfiguracji należą:

<span id="Desktop_Environments"></span>

#### Środowiska Graficzne

Zainstaluj i skonfiguruj środowiska, takie jak <a href="GNOME" class="wikilink" title="GNOME">GNOME</a>, <a href="KDE_Plasma" class="wikilink" title="KDE Plasma">KDE Plasma</a> lub <a href="Xfce" class="wikilink" title="Xfce">Xfce</a>.

Pełną listę można znaleźć w <a href=":Category:Desktop_environment" class="wikilink" title=":Category:Desktop environment">:Category:Desktop environment</a>.

<span id="Window_Managers"></span>

#### Menedżery okien

Skonfiguruj lekkie lub kafelkowe menedżery okien, takie jak <a href="i3" class="wikilink" title="i3">i3</a>, <a href="Sway" class="wikilink" title="Sway">Sway</a>, <a href="Hyprland" class="wikilink" title="Hyprland">Hyprland</a> lub <a href="xmonad" class="wikilink" title="xmonad">xmonad</a>.

Pełną listę można znaleźć w <a href=":Category:Window_managers" class="wikilink" title=":Category:Window managers">:Category:Window managers</a>

<span id="Display_Managers_(Login_Managers)"></span>

#### Menedżery wyświetlania (menedżery logowania)

Skonfiguruj menedżery sesji graficznych, takie jak <a href="Gnome" class="wikilink" title="GDM">GDM</a>, <a href="KDE" class="wikilink" title="SDDM">SDDM</a> lub <a href="LightDM" class="wikilink" title="LightDM">LightDM</a>.

<span id="Audio_Setup"></span>

#### Konfiguracja dźwięku

Włącz i skonfiguruj systemy <a href=":Category:Audio" class="wikilink" title="obsługi dźwięku">obsługi dźwięku</a>, takie jak <a href="PipeWire" class="wikilink" title="PipeWire">PipeWire</a>, <a href="PulseAudio" class="wikilink" title="PulseAudio">PulseAudio</a> lub <a href="ALSA" class="wikilink" title="ALSA">ALSA</a>.

<span id="Network_Management"></span>

#### Zarządzanie siecią

Do zarządzania połączeniami sieciowymi użyj narzędzi takich jak <a href="NetworkManager" class="wikilink" title="NetworkManager">NetworkManager</a> lub <a href="systemd-networkd" class="wikilink" title="systemd-networkd">systemd-networkd</a>.

<span id="Bluetooth_Support"></span>

#### Obsługa Bluetooth

Skonfiguruj <a href="Bluetooth" class="wikilink" title="Bluetooth">Bluetooth</a> za pomocą programu blueman lub innych narzędzi do zarządzania.

<span id="Power_Management"></span>

#### Zarządzanie zasilaniem

Skonfiguruj zarządzanie baterią, tryb uśpienia oraz hibernację na <a href="laptop" class="wikilink" title="laptopie">laptopie</a> za pomocą narzędzi takich jak <a href="Laptop#tlp" class="wikilink" title="tlp">tlp</a> lub usług systemu <a href="systemd" class="wikilink" title="systemd">systemd</a>.

<span id="Printing_and_Scanning"></span>

#### Drukowanie i skanowanie

Włącz <a href="Cups" class="wikilink" title="Cups">Cups</a>, aby uzyskać obsługę drukarek, oraz narzędzia takie jak Sane do obsługi urządzeń <a href="Scanners" class="wikilink" title="skanujących">skanujących</a>.

<span id="Tips_and_tricks"></span>

## Wskazówki i porady

<span id="Modularizing_your_configuration_with_modules"></span>

### Modularyzacja konfiguracji za pomocą modułów

<div lang="en" dir="ltr" class="mw-content-ltr">

</div>

<span id="See_also"></span>

## Zobacz też

- <a href="Overview_of_the_NixOS_Linux_distribution" class="wikilink" title="Przegląd dystrybucji Linux NixOS">Przegląd dystrybucji Linux NixOS</a>
- <a href="Comparison_of_NixOS_setups" class="wikilink" title="Porównanie konfiguracji NixOS">Porównanie konfiguracji NixOS</a> – tabela zestawiająca popularne warianty
- <a href="Configuration_Collection" class="wikilink" title="Zbiór konfiguracji">Zbiór konfiguracji</a> – obszerna lista dostępna w ramach wiki.
- <a href="Wil_T_Nix_Guides" class="wikilink" title="Przewodniki Wil T Nix">Przewodniki Wil T Nix</a> – poradniki w formie materiałów wideo w serwisie YouTube

<div lang="en" dir="ltr" class="mw-content-ltr">

</div>

<a href="Category:Desktop" class="wikilink" title="Category:Desktop">Category:Desktop</a> <a href="Category:Guide" class="wikilink" title="Category:Guide">Category:Guide</a> <a href="Category:NixOS" class="wikilink" title="Category:NixOS">Category:NixOS</a>
