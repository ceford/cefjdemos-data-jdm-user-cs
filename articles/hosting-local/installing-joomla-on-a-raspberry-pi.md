<!--
{
    "source": "https://docs.joomla.org/Installing_Joomla_on_a_Raspberry_Pi",
    "title": "Instalace Raspberry Pi",
    "description": " ",
    "author": ""
}
-->

## Předmluva

**Poznámka: Tento dokument ještě není dokončen a plně otestován.**

<a href="https://www.raspberrypi.org/"
rel="nofollow noreferrer noopener">Raspberry Pi</a> je malý jednodeskový
počítač, který byl původně vyvinut na podporu výuky základů informatiky
ve školách a rozvojových zemích. Díky své všestrannosti se stal velmi
oblíbeným a používá se jako přehrávač médií, malý samostatný server apod.
Můžete jej použít jako webový server a nainstalovat na něj Joomla!.
Tato stránka ukazuje, jak zprovoznit web Joomla! na Raspberry Pi.

## Hardware

- **Raspberry Pi verze 3 Model B** – Existují různé modely Raspberry
  Pi. Můžete použít většinu modelů, které mají ethernetový port (typy
  Model B). Z důvodu výkonu však použijeme nejnovější verzi s největší
  pamětí RAM.
- **karta micro SD** – Pro operační systém + webový server + Joomla.
  (RPi verze 3 model B používá micro SD, jiné verze mohou používat běžné
  SD karty)
- **adaptér 5 V (1 A)** – pro napájení Raspberry Pi je třeba převést
  síťové napětí (230 V nebo 110 V) na 5 V. Raspberry Pi potřebuje
  přibližně 1 A, případně více, pokud k němu připojíte zařízení USB.
- standardní **ethernetový kabel** – k připojení RPi k místní síti /
  routeru / internetu.

## Instalace operačního systému

Operační systém Raspbian je verze Linuxu Debian speciálně zkompilovaná
pro Raspberry Pi. K dispozici jsou dvě verze
<a href="https://www.raspberrypi.com/software/"
rel="nofollow noreferrer noopener">Raspbianu</a>: **Raspbian
Jessie with Pixel Lite** (verze s desktopovým prostředím PIXEL založeným
na Debianu Jessie) a **Raspbian Jessie Lite** (minimální verze založená
na Debianu Jessie). Protože Raspberry Pi používáme jako webový server pro
Joomlu, grafické uživatelské rozhraní potřebovat nebudeme.

**Stáhněte** <a href="https://www.raspberrypi.org/downloads/raspbian/"
rel="nofollow noreferrer noopener">Raspbian Jessie Lite</a> a rozbalte
stažený soubor, např. **2016-09-23-raspbian-jessie-lite.zip** (306
MB), na **2016-09-23-raspbian-jessie-lite.img** (1,4 GB).

Nyní potřebujeme zkopírovat soubor .img na kartu (micro) SD. Můžete
použít nástroj s grafickým rozhraním, například
<a href="https://unetbootin.github.io/"
rel="nofollow noreferrer noopener">UNetbootin</a> (pro
Windows, Mac OS X a Linux), nebo to provést z příkazového řádku).

**Buďte opatrní**, když zapisujete diskový obraz *.img* na jiný disk.
Pokud zadáte nesprávný cílový disk, přepíšete jej souborem *.img*, čímž
se disk stane nepoužitelným a dojde ke ztrátě dat.

### Windows

V terminálu (CMD) zkontrolujte, které zařízení odpovídá kartě SD, a
proveďte něco podobného:

```
    dd bs=1M if=c:\temp\2016-09-23-raspbian-jessie-lite.img od=[the device of your SD Card]
```

Viz také <a
href="https://www.raspberrypi.org/documentation/installation/installing-images/windows.md"
rel="nofollow noreferrer noopener">Instalace obrazů operačního systému
pomocí Windows</a>

### Apple OSX

Zkontrolujte, které zařízení se používá pro kartu SD. V našem případě je
to *disk1s1* a v Terminálu provedeme:

```
    sudo dd bs=1M if=~/Downloads/2016-09-23-raspbian-jessie-lite.img of=/dev/disk1s1
```

Viz také: <a
href="https://www.raspberrypi.org/documentation/installation/installing-images/mac.md"
rel="nofollow noreferrer noopener">Instalace obrazů operačního systému
v systému MacOS</a>

### Linux

Připojíme čtečku karet SD s kartou (micro) SD k počítači. Pomocí příkazu
*dmesg* můžeme zjistit název zařízení karty SD. V našem případě dmesg
zobrazuje něco jako `[xxxxxx.xxxxxxx]  sdd: sdd1 sdd2`, což znamená, že máme
SD kartu se 2 oddíly. Obraz Raspbianu nezapisujte do oddílu, ale na celý
disk **sdd**.

K zápisu vstupního souboru (*if*) do výstupního souboru (*of*) s použitím
zadané velikosti bloku (*bs*) použijeme *dd* („Disk Dump“).

**Buďte opatrní**: *dd* zapíše data do zařízení bez jakéhokoli varování.
Dvakrát zkontrolujte, zda zapisujete na správné zařízení! Pokud zapíšete
na nesprávný disk, budete si příkaz *dd* navždy pamatovat jako
„Disk Destroyer“.

```bash
    sudo dd if=~/Downloads/2016-09-23-raspbian-jessie-lite.img of=/dev/sdd bs=4M
```

Viz také <a
href="https://www.raspberrypi.org/documentation/installation/installing-images/linux.md"
rel="nofollow noreferrer noopener">Instalace obrazů operačního systému
v systému Linux</a>

**VAROVÁNÍ pro verzi Raspbian Stretch** : aby SSH server fungoval již
od spuštění systému, je třeba na kořenovém oddílu vytvořit prázdný soubor
*ssh*.

## Připojení Raspberry Pi k LAN

Po nainstalování operačního systému Raspbian na SD kartu:

- Vložíme micro SD kartu do slotu pro SD kartu na Raspberry Pi.
- Připojíme ethernetový kabel k Raspberry Pi a k místní síti (připojíme jej k našemu routeru).
- Připojíme napájecí zdroj 5 V k Raspberry Pi.

Spuštění Raspberry Pi trvá přibližně 30 sekund. Musíme zjistit
IP adresu, abychom se k němu mohli připojit pomocí SSH. Můžeme použít
různé přístupy:

- přihlásit se do webového rozhraní routeru a vyhledat připojená zařízení;
- použít mobilní telefon připojený k Wi-Fi routeru pomocí aplikace pro
  skenování sítě s názvem **Fing Overlook**;
- použít příkaz jako **nmap**. Předpokládejme, že náš počítač má IP adresu
  **192.168.0**.25. Všechna ostatní zařízení ve stejném rozsahu sítě
  můžeme najít následujícím způsobem:
```
    sudo nmap -sP 192.168.0/24
```

To může zobrazit následující podrobnosti:

    Starting Nmap 6.47 ( http://nmap.org ) at 2016-10-22 17:42 CEST
    Nmap scan report for 192.168.0.35
    Host is up (0.00042s latency).
    MAC Address: 42:42:42:42:42:42 (Raspberry Pi Foundation)

K přihlášení k Raspberry Pi použijeme příkaz **ssh**.

```
    ssh pi@192.168.0.35
```

Při prvním připojení se zobrazí něco podobného:

    The authenticity of host '192.168.0.35 (192.168.0.35)' can't be established.
    ECDSA key fingerprint is 42:42:42:42:42:42:42:42:42:42:42:42:42:42:42:42.
    Are you sure you want to continue connecting (yes/no)?

Zvolíme **Ano**

    Warning: Permanently added 192.168.0.35 (ECDSA) to the list of known hosts.
    pi@192.168.0.35's password:

a použijeme *výchozí heslo*: *raspberry*, po jehož úspěšném
zadání se zobrazí:

    The programs included with the Debian GNU/Linux system are free software;
    the exact distribution terms for each program are described in the
    individual files in /usr/share/doc/*/copyright.

    Debian GNU/Linux comes with ABSOLUTELY NO WARRANTY, to the extent
    permitted by applicable law.
    pi@raspberrypi:~ $

Raspberry Pi můžeme nakonfigurovat pomocí textového rozhraní prostřednictvím:

    sudo raspi-config

### Nástroj pro konfiguraci softwaru Raspberry Pi (raspi-config)

Pomocí tohoto konfiguračního nástroje změníme pouze následující nastavení.

#### 1 Rozšířit souborový systém

Ve výchozím nastavení je místo na SD kartě stejně velké jako soubor
.img o velikosti 1,4 GB, který jste použili k vytvoření SD karty pro
Raspberry Pi. Pomocí této možnosti můžete získat zbývající místo na disku.

#### 2 Změnit heslo uživatele

Z bezpečnostních důvodů je nejlepší co nejdříve **změnit výchozí heslo**
„raspberry“.

#### 3 Možnosti spuštění

Chceme, aby se Raspberry Pi spouštělo do textové konzole

##### B2 Automatické přihlášení do konzole Textová konzole, automatické přihlášení jako uživatel „pi“

#### 9 Pokročilé možnosti

##### A3 Rozdělení paměti

Protože budeme Raspberry Pi používat jako server bez připojení k monitoru,
můžeme snížit paměť vyhrazenou pro GPU z 64 na **16**

#### 5 Možnosti internacionalizace

##### I2 Změnit časové pásmo

Časové pásmo změníme na naše vlastní časové pásmo (např. Europe/Amsterdam)

Po provedení všech změn Raspberry Pi restartujeme a znovu se přihlásíme
pomocí nového hesla.

    ssh pi@192.168.0.35

Nyní je čas nainstalovat vše ostatní.

## Aktualizace softwaru

Před instalací čehokoli dalšího:

- **aktualizujeme** seznam verzí softwaru ze všech externích
  repozitářů
    sudo apt-get update

- **aktualizujeme** veškerý nainstalovaný software
    sudo apt-get upgrade

**Aktualizace seznamu verzí a aktualizace veškerého softwaru by se měla
provádět pravidelně.**

## Webový server Nginx

Rychlou a odlehčenou alternativou k webovému serveru Apache je stále
populárnější webový server **Nginx**.

### Instalace Nginx

Nainstalujeme nginx a všechny závislosti (čti: software, který nginx
potřebuje ke své práci) pomocí

    sudo apt-get install nginx

Zobrazí se zpráva podobná této:

    Reading package lists... Done
    Building dependency tree
    Reading state information... Done
    The following extra packages will be installed:
     fontconfig-config fonts-dejavu-core libfontconfig1 libgd3 libjbig0 libtiff5 libvpx1 libxpm4 libxslt1.1 nginx-common nginx-full
    Suggested packages:
     libgd-tools fcgiwrap nginx-doc ssl-cert
    The following NEW packages will be installed:
     fontconfig-config fonts-dejavu-core libfontconfig1 libgd3 libjbig0 libtiff5 libvpx1 libxpm4 libxslt1.1 nginx nginx-common nginx-full
    0 upgraded, 12 newly installed, 0 to remove and 0 not upgraded.
    Need to get 3,550 kB of archives.
    After this operation, 8,666 kB of additional disk space will be used.
    Do you want to continue? [Y/n] y

Volbou „y“ se nainstaluje nginx a všechny potřebné balíčky.

Instalaci můžete ověřit pomocí prohlížeče. Přejděte na IP adresu svého
Raspberry Pi, v našem případě na
<a href="http://192.168.0.35/"
rel="nofollow noreferrer noopener">http://192.168.0.35/</a>. Měli byste
vidět zprávu podobnou této:

    Welcome to nginx on Debian!
    If you see this page, the nginx web server is successfully installed and working on Debian. Further configuration is required.
    For online documentation and support please refer to nginx.org
    Please use the reportbug tool to report bugs in the nginx package with Debian.
    However, check existing bug reports before reporting a  new bug.
    Thank you for using debian and nginx.

#### Spuštění a zastavení Nginx

Po instalaci se Nginx automaticky spustí. Můžete:

- Zastavit Nginx: sudo service nginx stop
- Spustit Nginx: sudo service nginx start
- Restartovat Nginx: sudo service nginx restart

### Konfigurace Nginx

#### Globální konfigurace Nginx

V globální konfiguraci Nginx můžeme nastavit výchozí ukládání do mezipaměti
atd. Raspberry Pi 3 používá 64bitový **čtyřjádrový** procesor ARM Cortex-A53
s frekvencí 1,2 GHz. Pokud máte starší verzi s menším počtem jader CPU, měli
byste použít

    sudo nano /etc/nginx/nginx.conf

a změnit hodnotu „worker_processes“ tak, aby odpovídala počtu CPU vašeho
zařízení. Ve výchozím nastavení je nastavena takto:

    worker_processes 4;

takže u Raspberry Pi 3 ji nemusíte měnit.

Po změně konfigurace Nginx nebo konfigurace virtuální domény musíte provést

    sudo nginx reload

aby se změny projevily.

#### Virtuální domény

Pomocí virtuálních domén je možné provozovat více webových stránek Joomla
na stejném serveru.

Umístěte každý web do samostatné složky ve výchozím webovém kořenu /var/www/,
například:

- /var/www/example.com/
- /var/www/voorbeeld.nl/
    sudo mkdir /var/www/example.com
    sudo mkdir /var/www/voorbeeld.nl

Pro každý web vytvoříme virtuální doménu, což je v podstatě textový
soubor s informacemi specifickými pro danou doménu:

- /etc/nginx/sites-available/example.com
    server {
    listen 80;
    server_name example.com www.example.com;
    root /var/www/example.com;

    access_log /var/log/nginx/example.com.access_log;
    error_log /var/log/nginx/example.com.error_log info;

    location / {
      index index.php index.html index.htm;
      }
    }

- /etc/nginx/sites-available/voorbeeld.nl
    server {
    listen 80;
    server_name voorbeeld.nl www.voorbeeld.nl;
    root /var/www/voorbeeld.nl;

    access_log /var/log/nginx/voorbeeld.nl.access_log;
    error_log /var/log/nginx/voorbeeld.nl.error_log info;

    location / {
      index index.php index.html index.htm;
      }
    }

Každý web musíme povolit vytvořením odkazu z adresáře /etc/nginx/sites-enabled/
na virtuální doménu v adresáři „sites-available“. Pro každou virtuální doménu
vytvoříme symbolický odkaz:

    sudo ln -s /etc/nginx/sites-available/example.com /etc/nginx/sites-enabled/example.com
    sudo ln -s /etc/nginx/sites-available/voorbeeld.nl /etc/nginx/sites-enabled/voorbeeld.nl

Aby se konfigurace této virtuální domény projevila, provedeme

    sudo nginx reload

a pokud bylo vše správně nakonfigurováno, zobrazí se:

    Reloading nginx configuration: nginx.

## Databáze

Můžeme nainstalovat MariaDB nebo MySQL; Joomla bude fungovat s oběma.
Nainstalujme MariaDB pomocí:

    sudo apt-get install mariadb-server

Během instalace je třeba zadat heslo pro uživatele **root**.
Vytvořme **heslo databáze**, například
**correcthorsebatterystaple**.

Nakonec zvýšíme zabezpečení naší instalace MariaDB odstraněním účtů root,
ke kterým lze přistupovat z prostředí mimo lokálního hostitele,
účtů anonymních uživatelů a testovací databáze. To můžeme provést pomocí

    mysql_secure_installation

## PHP

Pro PHP nainstalujeme **php-fpm** (FastCGI Process Manager), který
běží jako démon a přijímá požadavky Fast/CGI. Dále nainstalujeme
**php5-mysql**, což je modul pro připojení k databázím MySQL
přímo z PHP skriptů.

novější php7 by se mělo nainstalovat pomocí

    sudo apt-get install php-fpm php-mysql

Nyní musíme Nginx informovat, že má pro soubory .php používat php-fpm.
Do našich virtuálních domén přidáme několik řádků:

    sudo nano /etc/nginx/sites-available/example.com

přidejte:

    location ~ \.php$ {
    fastcgi_pass unix:/var/run/php/php7.0-fpm.sock;
    fastcgi_index index.php;
    include fastcgi_params;
    }

Otestujte to vytvořením následujícího souboru PHP:

    sudo nano /var/www/example.com/test.php

Pomocí prohlížeče ověříme, zda se na adrese
<a href="http://192.168.0.35/example.com/test.php"
rel="nofollow noreferrer noopener">http://192.168.0.35/example.com/test.php</a>
zobrazuje konfigurační stránka PHP.

## Joomla!

- k dokončení
```
    sudo wget https://github.com/joomla/joomla-cms/releases/download/3.6.3/Joomla_3.6.3-Stable-Full_Package.zip
    sudo unzip -x Joomla_3.6.3-Stable-Full_Package.zip
```

## Připojení Raspberry Pi k internetu

Chceme, aby lidé na internetu mohli navštívit naše webové stránky Joomla
na zařízení Raspberry Pi. Abychom toho dosáhli, musíme **nakonfigurovat
náš internetový router**, aby přesměrovával veškerý **příchozí provoz**
na portu 80 **na naše Raspberry Pi**.

Pomocí webového prohlížeče se připojte k webovému rozhraní svého routeru.
Router se obvykle nachází na první adrese vašeho rozsahu IP, v našem
případě na adrese 192.168.0.1. V routeru nakonfigurujeme
**přesměrování portů**:

- Externí IP adresa: 0.0.0.0
- Počáteční externí port: 80
- Koncový externí port: 80
- Interní IP adresa: 192.168.0.35 ( = naše Raspberry Pi)
- Počáteční interní port: 80
- Koncový interní port: 80
- Protokol: TCP

Ujistěte se, že je povoleno.

Pokud vše funguje správně, měli byste při návštěvě své externí IP adresy
vidět vlastní webové stránky Joomla na zařízení Raspberry Pi (svou
externí IP adresu zjistíte pomocí nástroje, jako je
<a href="http://www.whatsmyip.org/"
rel="nofollow noreferrer noopener">whatsmyip.org</a>).

### Použití názvu domény

Předpokládejme, že naše externí IP adresa je 42.42.42.42. Dále
předpokládejme, že jsme zaregistrovali název domény example.com. Naše
stránky Joomla na zařízení Raspberry Pi chceme zpřístupnit návštěvníkům,
kteří navštíví example.com. Pokud nám registrátor domény umožňuje
konfigurovat server **Domain Name System (DNS)**, budeme muset v DNS
vytvořit **záznam MX**, který bude ukazovat náš **název domény na**
naši **IP adresu** 42.42.42.42. Upozorňujeme, že může trvat až 24 hodin,
než všichni poskytovatelé internetu přesměrují provoz svých zákazníků
na nakonfigurovaný záznam MX.

### Statická IP adresa

Většina routerů bude zařízení Raspberry Pi stále přidělovat stejnou
interní IP adresu. Někdy je lepší nastavit zařízení Raspberry Pi tak,
aby používalo statickou IP adresu:

    sudo nano /etc/network/interfaces

změňte

    iface eth0 inet static

na

    iface eth0 inet static
    address 192.168.0.35
    netmask 255.255.255.0
    gateway 192.168.0.1

Brána je IP adresa vašeho routeru. Můžete ji také zjistit pomocí příkazu

    route

# Externí odkazy

- <a href="https://raspberrypi.org"
  rel="nofollow noreferrer noopener">Raspberry Pi Foundation</a> (RPF) -
  oficiální webové stránky a fóra
- <a href="http://elinux.org/RaspberryPiBoard"
rel="nofollow noreferrer noopener">Raspberry Pi Wiki</a>,
  podporovaná nadací RPF
- Video prezentace
  <a href="https://youtu.be/u2MFQCoexD0"
  rel="nofollow noreferrer noopener">Joomla na Raspberry
  Pi (s Nginxem)</a> na Joomladay Germany 2013 v Norimberku v Německu

*Přeložil openai.com*