<!--
{
    "source": "https://docs.joomla.org/",
    "title": "Lok\u00e1ln\u00ed hosting s XAMPP",
    "description": " ",
    "author": ""
}
-->

## Úvod

XAMPP je snadno instalovatelný balíček, který obsahuje webový server Apache,
PHP, XDEBUG a databázi MySQL. To vám umožňuje vytvořit prostředí potřebné
ke spuštění Joomla! na vašem lokálním počítači. Nejnovější
verze XAMPP je k dispozici na webu
[Apache Friends](https://www.apachefriends.org/index.html). Ke stažení
jsou verze pro Linux, Windows a Mac OS X. Stáhněte si balíček
pro svou platformu.

*Důležitá poznámka týkající se XAMPP a Skype:* Apache a Skype oba používají
port 80 jako alternativu pro příchozí připojení. Pokud používáte Skype,
přejděte do panelu Nástroje–Možnosti–Pokročilé–Připojení a zrušte zaškrtnutí
volby *Použít porty 80 a 443 jako alternativu pro příchozí připojení*. Pokud se Apache
spouští jako služba, obsadí port 80 dříve, než se spustí Skype, a
problém neuvidíte. Pro jistotu však tuto volbu ve Skypu zakažte.

## Instalace

Instalace na jakékoli platformě je velmi jednoduchá – použijte instalační program. Neexistuje žádný 
skutečný manuál ani příručka pro XAMPP. Dokumentace je ve formě často kladených otázek 
odkazovaných ze stránky se staženými soubory. 

### Instalace v systému Windows

V systému Windows se doporučuje nainstalovat XAMPP do adresáře „c:\xampp“ (nikoli do
„c:\program files“). Pokud to uděláte, vaše Joomla! (a všechny ostatní místní
složky webů) budou umístěny ve složce „c:\xampp\htdocs“. (Podle
zvyklostí se veškerý webový obsah umisťuje do složky „htdocs“.)

Pokud máte více serverů HTTP (například IIS), můžete změnit port, na kterém xampp
naslouchá. V souboru \apache\conf\httpd.conf upravte řádek Listen 80 na
Listen \[portnumber\] (např.: „Listen 8080“).

<div class="alert alert-info">

### Výukový program v časopisu Joomla Community

Podrobný návod k instalaci XAMPP v systému Windows spolu s Joomla 4 Beta,
Joomla Patch Testerem a Gitem najdete v tomto [článku časopisu Joomla Community](https://magazine.joomla.org/all-issues/june-2020/github-installing-git).
</div>

Instalace XDebug: [XAMPP – nastavení XDebug pro PHP 8](https://odan.github.io/2020/12/03/xampp-xdebug-setup-php8.html)

### Instalace v systému Linux

#### Instalace XAMPP

Na stránce se staženými soubory stáhnete instalační program xampp-linux-x64-8.2.12-0-installer.run,
kde 8.2.12 je nejnovější verze. Spuštěním instalačního souboru nainstalujete Apache2, 
MySQL a PHP.

Po instalaci použijte k zastavení a spuštění služeb následující příkazy:
```sh
    sudo /opt/lampp/lampp start
    sudo /opt/lampp/lampp stop
```

#### Otestování místního serveru XAMPP

Otevřete prohlížeč a přejděte na

    http://localhost

Soubor index.php vás přesměruje na

    http://localhost/xampp

Zde najdete pokyny ke změně výchozích
uživatelských jmen a hesel. Na počítači, který neposkytuje soubory do internetu
ani sítě LAN, je změna výchozích údajů osobním rozhodnutím.

#### Získání Joomla

* Stáhněte nejnovější instalační archiv Joomla ve formátu zip
* Rozbalte jej na pevný disk
* Připojte se k localhostu pomocí FTP klienta Default
* Vytvořte složku pro Joomla na serveru localhost
* Přeneste rozbalené instalační soubory Joomla pomocí FTP do nově vytvořené složky Joomla.

##### Důležité:

- Instalace xammp nastaví správné Vlastnictví souborů a oprávnění.
- Použití **příkazu CHOWN** způsobí **problémy s Vlastnictvím v xampp**.
- **Použití nástroje nautilus** k manipulaci se složkami/soubory na localhostu
  **způsobí problémy s Vlastnictvím v xampp**.

#### Informace o databázi

- Hostitel: localhost
- Výchozí název databáze: test
- Výchozí uživatel databáze: root
- Výchozí heslo: **neexistuje** žádné výchozí heslo.
- Heslo administrátora: podle vašeho výběru.

Začátečníkům se doporučuje nainstalovat ukázková data.

Po instalaci odstraňte instalační adresář a přejděte ve
prohlížeči na: `http://localhost/yournewjoomlafolder` nebo
`http://localhost/yournewjoomlafolder/administrator`.

#### Vytvoření odkazu v nabídce Ubuntu

##### Vytvoření grafického rozhraní xammp propojeného s nabídkou Ubuntu

Otevřete Terminál a zadejte

    sudo nano /usr/share/applications/xampp-control-panel.desktop

Poté zkopírujte následující text do editoru nano a uložte jej.

    [Desktop Entry]
    Encoding=UTF-8
    Name=XAMPP Control Panel
    Comment=Start and Stop XAMPP
    Exec=gksudo "python /opt/lampp/share/xampp-control-panel/xampp-control-panel.py"
    Icon=/usr/share/icons/Tango/scalable/devices/network-wired.svg
    Terminal=false
    Type=Application
    Categories=GNOME;Application;Network;
    StartupNotify=true

Pokud se ovládací panel nespustí, zkuste příkaz Exec
spustit přímo v terminálu:

    gksudo "python /opt/lampp/share/xampp-control-panel/xampp-control-panel.py"

Pokud se zobrazí chyba:

    Error importing pygtk2 and pygtk2-libglade

Nainstalujte chybějící knihovny:

    sudo apt-get install python-glade2

#### PHP debugger XDebug

Balíček XAMPP pro Linux neobsahuje PHP debugger XDebug.
Instalace XDebug v Debianu nebo Ubuntu:

- Nainstalujte balíček *build-essential*:

    sudo apt-get update
    sudo apt-get install build-essential
    sudo apt-get install autoconf

- Stáhněte [vývojový balíček](http://www.apachefriends.org/en/xampp-linux.html)
pro svou verzi XAMPP a rozbalte jej přes stávající instalaci:

    sudo tar xvfz xampp-linux-devel-1.7.7.tar.gz -C /opt

- Sestavte XDebug:

    wget http://xdebug.org/files/xdebug-2.1.3.tgz
    tar xzf xdebug-2.1.3.tgz
    cd xdebug-2.1.3/
    /opt/lampp/bin/phpize

Poté se v konzoli zobrazí následující výstup…

    Configuring for:
    PHP Api Version:         20090626
    Zend Module Api No:      20090626
    Zend Extension Api No:   20090626

    ./configure --with-php-config=/opt/lampp/bin/php-config
    make
    sudo make install

Poté bude výstup vypadat takto. Sledujte prosím uvedený adresář.

    Installing shared extensions:     /opt/lampp/lib/php/extensions/no-debug-non-zts-20090626/

Vytvořte ve složce temp adresář, do kterého se budou ukládat datové
soubory generované XDebug:

    sudo mkdir /opt/lampp/tmp/xdebug
    sudo chmod a+rwx -R /opt/lampp/tmp/xdebug

Alternativní instalace:

Instalace pomocí komunitní knihovny rozšíření PHP (PECL) dodávané s
xampp:

    sudo /opt/lampp/bin/pecl install xdebug

V Ubuntu/Debianu můžete instalovat pomocí:

    apt-get install php5-xdebug

(upozornění: tím se z repozitářů apt nainstaluje také Apache a PHP).

##### Upozornění pro uživatele 64bitových systémů

Při kompilaci XDebug nebo instalaci prostřednictvím apt-get se při
(re)startování xampp zobrazí chyba:

    /opt/lampp/lib/php/extensions/no-debug-non-zts-20090626/xdebug.so: wrong ELF class: ELFCLASS64

Důvodem je, že xampp běží jako 32bitová aplikace, zatímco XDebug je
64bitový. Tento problém vyřešíte buď vytvořením xdebug.so na 32bitovém
počítači, nebo jeho stažením z adresy:

    http://code.activestate.com/komodo/remotedebugging/

Stáhněte soubor „PHP Remote Debugging Client“ pro „Linux (x86)“.
Rozbalte obsah souboru ve svém počítači. Tento komprimovaný soubor
obsahuje několik složek s čísly verzí, například 4.4, 5.0, 5.1 … 5.3
a další. Otevřete složku s nejvyšším číslem verze nebo tu, která vám
vyhovuje, a poté ručně zkopírujte soubor „xdebug.so“ do následujícího
umístění; v případě potřeby jej přepište:

    /opt/lampp/lib/php/extensions/no-debug-non-zts-20090626/

Nezapomeňte, že toto umístění se ve vašem počítači může lišit.

### Instalace v systému Mac OS X

Mac OS X ve výchozím nastavení obsahuje server Apache, většina
vývojářů však bude dávat přednost integrovaným nástrojům a možnostem
konfigurace, které poskytuje XAMPP.

Stejně jako u většiny programů na Macu je instalace velmi snadná.
Navštivte web [Apache Friends](https://www.apachefriends.org/) a stáhněte
instalační program (xampp-osx-8.2.4-0-installer.dmg). Dvojitým kliknutím na
stažený instalační program zahájíte proces instalace.

Server spustíte otevřením aplikace „XAMPP Control.app“ a stisknutím
tlačítka Start vedle položky Apache.

#### Řešení drobných problémů

Mnoho uživatelů Macu má v této fázi určité potíže, když se pokouší
nastavit další instanci Apache ve svém počítači. Pokud nemůžete spustit
Apache v XAMPP, máte dvě možnosti:
**Můžete změnit port, na kterém XAMPP naslouchá.** V souboru
\Applications\XAMPP\xamppfiles\etc\httpd.conf upravte řádek
„Listen 80“ na Listen \[portNumber\]. Například:

    Listen 8080

**Můžete změnit port, na kterém naslouchá předinstalovaný server
Apache.** Ve Finderu přejděte do adresáře „/etc“ (CMD+SHIFT+G); odtud
budete moci procházet běžně skryté soubory Apache. Najděte složku
s názvem Apache2 a upravte soubor „http.conf“. Upravte řádek
„Listen 80“ na Listen \[portNumber\]. Například:

    Listen 8080

*Poznámka: Pokud se rozhodnete změnit port předinstalovaného serveru
Apache, může být nutné restartovat počítač, aby se změny projevily.
K úpravě těchto souborů se také budete muset ověřit jako správce.*

### Test instalace XAMPP

Po instalaci XAMPP a spuštění služby Apache pomocí nástroje XAMPP
Control Panel ji můžete otestovat otevřením prohlížeče a přechodem na
adresu `http://localhost`. Měla by se zobrazit uvítací obrazovka XAMPP
podobná té níže.

![Úvodní stránka XAMPP](../../../en/images/hosting-local/local-hosting-with-xampp/01-local-hosting-xampp.png)

V horní nabídce vyberte odkaz `phpinfo()`. Zobrazí se dlouhá stránka
s informacemi o konfiguraci PHP, jak je znázorněno níže.

![Stránka s informacemi o verzi PHP v XAMPP](../../../en/images/hosting-local/local-hosting-with-xampp/02-local-hosting-xampp-php.png)

V tomto okamžiku je XAMPP úspěšně nainstalován. Všimněte si položky
*Loaded Configuration File*. V následující části budeme tento soubor
upravovat za účelem konfigurace XDebug.

*Přeložil openai.com*

