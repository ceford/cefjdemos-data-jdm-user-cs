<!--
{
    "source": "https://jdocmanual.org/",
    "title": "DDEV Hosting: Mac",
    "description": "Nau\u010dte se nastavit notebook pro v\u00fdvoj a testov\u00e1n\u00ed Joomly pomoc\u00ed DDEV a kontejner\u016f Docker, kter\u00e9 umo\u017e\u0148uj\u00ed rychle m\u011bnit verzi PHP, datab\u00e1zi a webov\u00fd server ",
    "author": ""
}
-->

## Úvod

Hostovat veřejný web na notebooku není praktické! Mnoho vývojářů webů však používá notebook nebo stolní počítač k testování a experimentování. Může to být zdarma a není to obtížné pro nikoho, kdo se chce učit. Tento článek popisuje základní kroky. Dejte si však pozor, můžete narazit na mnoho dalších článků na toto téma, z nichž některé popisují zastaralé technologie!

Na konci budete schopni vytvořit tolik webů, kolik potřebujete pro účely testování a vývoje. Až budete spokojeni, můžete vývojový web nasadit na veřejný webový server. Tato část zde není popsána.

Obsah článku vychází z kroků potřebných pro instalaci na MacBooku Pro. V počítači s Windows nebo Linuxem by měl být postup velmi podobný.

### Poděkování

Tento článek vychází z prezentací, které přednesl René Kreijveld na Joomla World Conference 2026 a v Joomla User Group London (listopad 2026). Některé reference:

- [DDEV](https://ddev.com/): Vývojová prostředí PHP a Node.js založená na Dockeru
- [ddev-joomla](https://code.kreijveld.com/renekreijveld/ddev-joomla): Bashové skripty pro podporu Joomly v DDEV
- [DDevUI](https://github.com/shiv122/ddev-ui): Vyladěná multiplatformní desktopová aplikace pro správu lokálních vývojových prostředí DDEV — vše, co umí ddev CLI, za nádherně navrženým uživatelským rozhraním. 
- [JWC26 Slides](https://us.list-manage.com/Ndc6Qb5YBGy?e=a88658a555&c2id=b04f3e04fc4297f655d67625b31cf25b&m=TRmKJynz6liF7Ml2rzDVm58MEFhV6rD255g_EmZuqwcgXBCxo7t_tHT63zh0): Vývoj Joomly s DDEV

## Co je DDEV a jak ho nainstalovat

DDEV je vývojová platforma založená na Dockeru pro PHP a Node.js, která poskytuje izolovaná prostředí pro jednotlivé projekty, například různé verze PHP a databází.

- DDEV je zdarma ...
- Pokyny jsou k dispozici [online](https://ddev.com/get-started).

![Web DDEV](../../../en/images/hosting-local/ddev-hosting/01-ddev-site.png)

Nemějte obavy, pokud již máte nainstalovaný webový server, databáze a PHP. DDEV do nich nebude zasahovat.

### 1. Nainstalujte poskytovatele Dockeru Orbstack pomocí Homebrew

Homebrew je bezplatný open source správce balíčků pro macOS (a Linux/WSL), který pomocí příkazu brew v Terminálu instaluje, aktualizuje a odstraňuje software a vývojářské nástroje. Řeší složité řetězce závislostí a automatizuje správu softwaru pomocí jednotlivých příkazů v terminálu. Balíčky instaluje do vlastní struktury adresářů — obvykle do /opt/homebrew na počítačích Mac s Apple Silicon nebo do /usr/local na počítačích Mac s procesory Intel — aniž by rozptyloval soubory po celém systému. Další informace a pokyny k instalaci najdete na [webu Homebrew](https://brew.sh/).

OrbStack je odlehčená aplikace pro macOS, která spouští kontejnery Docker, virtuální počítače s Linuxem a jednouzlové clustery Kubernetes s menšími nároky na paměť a procesor než Docker Desktop. Je to aplikace pouze pro Mac a pro profesionální použití není zdarma. Jiné platformy mají jiné možnosti. Nainstalujete ji pomocí Homebrew takto:

```
brew install orbstack docker
```

Takto vypadá jako aplikace:

![Snímek obrazovky Orbstacku](../../../en/images/hosting-local/ddev-hosting/02-orbstack.png)

### 2. Ověřte, že je docker nainstalován

```
docker version

*Response:*
Client: Docker Engine - Community
    Version:           29.10.0
    ...
Server: Docker Engine - Community
    Engine:
    Version:          29.8.2
...
```

### 3. Nainstalujte DDEV

```
brew install ddev/ddev/ddev
...
```

### 4. Vytvořte místní certifikační autoritu

```
mkcert -install
    ... problem, so
brew install nss (and do mkcert -install again)
```

### 5. Vytvořte adresář pro všechny projekty

```
cd ~
mkdir ddev
```

### 6. Vytvořte adresář pro první projekt

```
mkdir ddev/jdev1
```

### 7. Přejděte do adresáře projektu

```
cd ddev/jdev1
```

### 8. Nakonfigurujte projekt

```
ddev config
    ...
    Use project root as site root and joomla as a project type
```

### 9. Spusťte projekt

```
ddev start
```

### 10. Spusťte projekt

Tím se aktivuje preferovaný prohlížeč a otevře kartu s nakonfigurovaným webem.

```
ddev launch (this will throw a 403 error because Joomla has not been installed)
```

### 11. Načtěte Joomlu

Existují dva způsoby:

- Načtení nejnovější verze Joomly pro běžnou uživatelskou instalaci
```
curl -sL https://www.joomla.org/latest > joomla.zip
unzip -q -o joomla.zip && rm $_
ddev config
ddev launch
```

- Naklonování repozitáře Joomly pro verzi vhodnou k testování, při kterém jsou potřeba změny JavaScriptu a CSS. Nejprve však nainstalujte git.
```
cd ..
git clone https://github.com/joomla/joomla-cms.git
mv joomla-cms jdev2
cd jdev2
... Follow the instructions in the joomla-cms repository README

ddev config
ddev launch
```

### 12. Nainstalujte Joomlu

Toto je běžný postup instalace s výjimkou toho, že všechny čtyři přihlašovací údaje k databázi jsou **db**.

Nyní máte plně funkční web Joomla!

## ddev-joomla

Jedná se o sadu multiplatformních skriptů dostupných v každém projektu Joomla v DDEV. Opakované úlohy převádí na jednotlivé příkazy. Mezi příklady patří vytvoření nového webu, přepnutí verze PHP, zálohy a další. Jedná se o open source řešení, které se samo aktualizuje.

### Instalace

```
sudo /bin/zsh -c "$(curl -fsSL https://code.kreijveld.com/renekreijveld/ddev-joomla/raw/branch/main/installer/ddev-joomla-installer.sh)"
```

Změňte vlastníka souboru .config/ddevjoomla/config tak, aby odpovídal uživateli.

Další podrobnosti najdete v [pokynech k instalaci](https://code.kreijveld.com/renekreijveld/ddev-joomla/wiki/1.-Installation). Toto je příklad jedn řádkového příkazu pro instalaci nového webu:

```
jaddsite -n joomlademo -p 8.5 -j -a
... 
    Where 
    -n = sitename
    -p = php version
    -j = download and install joomla
    -a = add Adminer (db management tool)
```

Úplný seznam nástrojů:

```
jddev 3.6, written by René Kreijveld.
Overview of all available ddev-joomla scripts.

jaddsite -- Add a new Joomla site to DDEV.
jdelsite -- Permanently delete a DDEV Joomla website and its files.
jclone -- Clone an existing DDEV Joomla project to a new project name.
jphpswitch -- Switch the PHP version of an existing DDEV Joomla project.
jlatest -- Download and extract a Joomla release into the current folder.
jdbdump -- Export the DDEV database to a SQL dump file.
jdbdumpall -- Export the DDEV database of all Joomla projects to SQL dump files.
jdbdumptable -- Export one table from the DDEV database to a SQL dump file.
jdbimp -- Import a SQL dump file into the DDEV database.
jbackup -- Full backup of a Joomla site (database dump + archive).
jbackupall -- Full backup of all DDEV Joomla projects (database dump + archive).
jxdb -- Displays xdebug status and enables or disables xdebug.
jddev-vsc-xdb -- Show the default VSCode launch.json for debugging with Xdebug.
joomlainfo -- Displays info about the Joomla project and shows DDEV description.
jsetconfig -- Set the essential DDEV values in the configuration.php of the current Joomla site.
jlistjoomlas -- List all Joomla sites found under the configured root folder.
gosite -- Navigate to the document root of a Joomla site.
setrights -- Set correct file (644) and folder (755) permissions recursively.
jddev-update -- Update all ddev-joomla scripts from the ddev-joomla repository main branch.
jddev-status -- Show the ddev-joomla configuration and the state of the installation.
```

Příklad: změňte verzi PHP a poté ji zkontrolujte pomocí `joomlainfo`:

![snímek obrazovky s údaji joomlainfo](5c042f5157b5630beaaa3d83fd5fdf8)

## DDevUI

Jedná se o volitelné grafické rozhraní pro správu lokálních vývojových prostředí DDEV — *vše, co dělá CLI ddev, v nádherně navrženém uživatelském rozhraní*.

### Instalace DDevUI

```
brew install --cask shiv122/tap/ddevui
```

Poté jej spusťte ze seznamu dostupných aplikací.

![snímek obrazovky ddevui](../../../en/images/hosting-local/ddev-hosting/03-ddevui.png)

## Ladění pomocí Xdebug

Ladění spočívá v nastavení bodu přerušení v kódu pomocí vašeho oblíbeného IDE a následném spuštění kódu až do tohoto místa načtením webové stránky. Příkazy pro získání stavu a povolení či zakázání xdebugu:
```
jxdb
    response: xdebug disabled
jxdb on
    response: Enabled xdebug
jxdb off
    reponse: Disabled xdebug
```

V kořenovém adresáři projektu vytvořte složku .vscode a soubor launch.json. Jejich obsah vytvořte pomocí `jddev-vsc-xdb` a výsledek vložte do souboru launch.json. Nastavte bod přerušení ve VSCode, nezapomeňte nastavit `jxdb on` a znovu načíst příslušnou stránku. Provádění by se mělo v bodě přerušení zastavit.

## Doplňky

DDEV obsahuje mnoho dalších nástrojů. Je velká pravděpodobnost, že budete potřebovat nástroj pro správu databáze, například phpMyAdmin nebo Adminer. Úplný seznam nástrojů:

```
ddev add-on list | more
    response: paged table of add-ons
ddev add-on list | grep phpMyAdmin
    response: │ ddev/ddev-phpmyadmin │ Web-based phpMyAdmin interface for MySQL, │

# in the root of a site:
ddev add-on get ddev/ddev-phpmyadmin
    response: 
    ...
    You can now use 'ddev phpmyadmin' to launch PhpMyAdmin
    ...
ddev phpmyadmin
    response: a few seconds and phpMyAdmin appears in a new browser tab
```

## Testování e-mailu

Mailpit je ve výchozím nastavení nainstalován v DDEV. Spustíte jej takto:

```
ddev mailpit
    response: a browser tab opens with the Mailpit GUI.
```

Přejděte na stránku Globální konfigurace ve svém webu Joomla a odešlete testovací zprávu s výchozím nastavením. Poté přejděte na kartu Mailpit a zkontrolujte, zda testovací zpráva dorazila.

*Přeložil openai.com*