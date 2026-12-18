<!--
{
    "source": "https://docs.joomla.org/No_original_yet",
    "title": "Lok\u00e1ln\u00ed hosting v Linuxu",
    "description": " ",
    "author": ""
}
-->

## Úvod

Tento článek se zabývá provozováním Joomly na osobním počítači s Linuxem
pro účely testování a vývoje. Popsané verze Linuxu pocházejí z rodiny
Debian-Ubuntu, konkrétně jde o Linux Mint. Ostatní distribuce jsou podobné,
ale mají odlišnou syntaxi příkazů a umístění souborů.

Je třeba nainstalovat sadu softwarových balíčků, která se často označuje jako
zásobník LAMP. Písmena označují Linux, Apache, MySQL a PHP. Software můžete
instalovat buď pomocí grafického uživatelského rozhraní (GUI), nebo pomocí
příkazového řádku v okně Terminálu. Jde o různé způsoby použití Správce balíčků
Synaptic.

## Instalace Apache pomocí GUI

V systémové nabídce označené logem LM vyberte Správa / Správce balíčků
Synaptic. Budete vyzváni k zadání hesla. Zadejte své přihlašovací heslo
a otevřete grafické rozhraní. Vpravo nahoře se nachází tlačítko `Hledat`.
Vyberte ho, zadejte **apache** a vyberte `Hledat`. Zaškrtněte políčko
`apache2` a v místní nabídce vyberte `Označit k instalaci`. Další místní okno
zobrazí seznam dalších balíčků potřebných pro podporu apache. Vyberte
`Označit`:

![správce balíčků Synaptic](../../../en/images/hosting-local/local-hosting-on-linux/01-synaptic-package-manager-gui.png)

Vyberte tlačítko `Použít` na horním panelu nástrojů a tlačítko `Použít`
v dialogu Souhrn. Apache bude nainstalován a nakonfigurován a proces skončí
dialogem **Změny byly použity**. Vyberte `Zavřít`.

Instalaci a funkčnost Apache můžete ověřit otevřením prohlížeče, kterým je
v nové instalaci Linuxu Mint ve výchozím nastavení Firefox, a zadáním
**localhost** do adresního řádku. Měla by se zobrazit Výchozí stránka Ubuntu
Apache2:

![výchozí stránka Apache](../../../en/images/hosting-local/local-hosting-on-linux/02-apache-default-page.png)

Stránka obsahuje užitečné informace o umístění souborů, které později nemusí
být tak snadno dostupné, takže si možná budete chtít tuto stránku vytisknout
na papír nebo do souboru PDF.

## Instalace PHP pomocí CLI

PHP je pravděpodobně nejlepší nainstalovat pomocí příkazového řádku. Jedním
z důvodů je, že v době psaní tohoto článku Správce balíčků Synaptic nabízí
pouze PHP8.1, ačkoli PHP8.2 je již nějakou dobu k dispozici a lze jej
nainstalovat z repozitáře třetí strany. Dobrý popis postupu najdete v tomto
výukovém programu s částmi Quickstart
a Detailed.

Nejprve zavřete grafické rozhraní Správce balíčků Synaptic, poté otevřete okno
Terminálu a postupně zadejte následující příkazy:

```bash
sudo add-apt-repository ppa:ondrej/php
sudo apt update
sudo apt install php8.2 php8.2-cli php8.2-{bz2,curl,mbstring,intl}
sudo apt install php8.2-fpm
sudo a2enconf php8.2-fpm
sudo systemctl reload apache2
```

V prohlížeči ověřte, zda výchozí stránka localhost stále funguje.

## Instalace MySQL nebo MariaDB

Informace o každém z těchto databázových balíčků můžete vyhledat na webu.
MySQL je tradiční volbou, ale převzala jej společnost Oracle a nyní je méně
oblíbený. MariaDB je otevřenou náhradou za MySQL s možností přímé náhrady
a dalšími funkcemi. Oba databázové systémy fungují s Joomlou! 5, ale přechod
z jednoho na druhý není snadný. Tabulky je nutné exportovat a importovat.
Joomla! 5 vyžaduje konkrétní minimální verze, které Linux Mint nabízí
prostřednictvím Správce balíčků Synaptic.

Otevřete grafické rozhraní Správce balíčků Synaptic a vyhledejte buď
mysql-server, nebo mariadb-server. Zaškrtněte políčko u položky končící na
-server. Vyberte `Označit k instalaci` a poté `Použít` na horním panelu
nástrojů. Během instalace můžete otevřít panel Podrobnosti a sledovat,
co se děje. Po dokončení vyberte `Zavřít`.

Funkčnost databáze můžete otestovat zadáním příkazu `mysql` do příkazového
řádku. To platí pro MySQL i MariaDB. Měla by se zobrazit chybová zpráva
`Access denied`, což je v pořádku, protože to znamená, že instalace databáze
skutečně funguje.

## Instalace phpMyAdminu

phpMyAdmin je grafický nástroj pro správu databází, který budete potřebovat k vytváření a správě databází. V grafickém rozhraní Správce balíčků Synaptic vyhledejte **phpmyadmin**. Zaškrtněte jeho políčko a zvolte `Mark for Installation`. Po stažení se zobrazí výzva k výběru `Webserver to reconfigure automatically`. Zaškrtněte `apache2` a poté klikněte na tlačítko `Next`. Na další konfigurační obrazovce ponechte zaškrtnuté políčko `Configure database...` a zvolte `Next`.

Zvolte heslo aplikace pro uživatele phpmyadmin. Otestujte instalaci: do adresního řádku prohlížeče zadejte localhost/phpmyadmin. Měla by se zobrazit přihlašovací obrazovka phpMyAdminu. Pomocí uživatelského jména phpmyadmin a hesla, které jste zadali během instalace, se budete moci přihlásit. Nebudete však moci vytvářet žádné databáze! Chcete-li problém vyřešit, musíte v okně Terminálu jako uživatel root upravit konfigurační soubor:

```bash
sudo nano /etc/phpmyadmin/config.inc.php
```

Najděte dva řádky obsahující // $cfg['Servers'][$i]['AllowNoPassword'] = TRUE; a odstraňte úvodní lomítka, čímž je odkomentujete. Oba dva!

Poté se z příkazového řádku přihlaste k mysql, vytvořte nového uživatele a přidělte tomuto uživateli všechna oprávnění:
```bash
sudo mysql
CREATE USER 'admin'@'localhost' IDENTIFIED BY '';
GRANT ALL PRIVILEGES ON *.* TO 'admin'@'localhost' WITH GRANT OPTION;
exit
```

Poté se vraťte do phpMyAdminu a zkuste se přihlásit s uživatelským jménem **admin** a bez hesla. Měli byste vidět všechny databáze a být schopni vytvářet nové databáze.

## Priorita souboru index

Výchozí umístění webových stránek v Ubuntu/Linux Mint je /var/www/html. Pokud vypíšete obsah tohoto adresáře, uvidíte, že obsahuje soubor index.html s obsahem výchozí stránky Ubuntu Apache2. V tomto adresáři vytvořte soubor s názvem index.php s následujícím obsahem:

```php
<?php echo phpinfo();
```

Znovu načtěte localhost. Nic se nezmění! Do adresního řádku URL zadejte **localhost/index.php** a zobrazí se stránka s informacemi o verzi PHP. Toto chování je řízeno výchozí konfigurací Apache, kterou lze změnit povolením modulu Apache `dir` a úpravou jeho konfigurace:

```bash
sudo a2enmod dir
sudo nano /etc/apache2/mods-enabled/dir.conf
```

Přesuňte index.php na začátek seznamu. Poté restartujte Apache:

```bash
sudo systemctl restart apache2
```

Tentokrát by se po zadání samotného **localhost** do adresního řádku měl zobrazit obsah souboru index.php, tedy stránka s informacemi o PHP.

## Virtuální hostitelé

Při výchozí instalaci Linuxu jsou systémové soubory v kořenovém adresáři (/) a datové soubory uživatelů v domovském adresáři (/home/myusername). To může představovat problém, protože výchozí uživatel Apache, www-data, nemusí mít odpovídající oprávnění k vytváření souborů v prostoru uživatelských souborů. Nejlepším řešením je vytvořit virtuální hostitele.

Nejprve je potřeba modul, který Apache umožní přepínat jeho uživatele a skupinu podle jednotlivých uživatelů:

```bash
sudo apt-get install libapache2-mpm-itk
sudo a2enmod mpm_itk
```

Dále vytvořte kopii konfiguračního souboru výchozího webu a upravte ji:

```bash
cd /etc/apach2/sites-available
sudo cp 000-default.conf username.localhost.conf
sudo nano username.localhost.conf
```

Konfigurační soubor výchozího webu obsahuje komentáře vysvětlující jeho
obsah. Níže jsou v ukázce vynechány. Odkomentujte řádek ServerName a změňte
všechny výskyty `username` na své vlastní uživatelské jméno.

```xml
<VirtualHost *:80>
        ServerName username.localhost
        ServerAdmin webmaster@localhost
        DocumentRoot /home/username/public_html
        <IfModule mpm_itk_module>
                AssignUserId username username
        </IfModule>
        <Directory /home/username/public_html/ >
                Options Indexes FollowSymLinks
                AllowOverride None
                Require all granted
        </Directory>
        ErrorLog ${APACHE_LOG_DIR}/error.log
        CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
```

Povolte nový web a restartujte Apache:

```bash
sudo a2ensite username.localhost
sudo systemctl reload apache
```

Pro přidání záznamu pro nový virtuální hostitel vytvořte záznam v souboru /etc/hosts.
Jinak ho bude váš prohlížeč hledat na internetu.

```bash
sudo nano /etc/hosts
```

Po dokončení bude vypadat přibližně takto:

```bash
127.0.0.1       localhost
127.0.0.1       username.localhost
127.0.1.1       hostname

# The following lines are desirable for IPv6 capable hosts
::1     ip6-localhost ip6-loopback
fe00::0 ip6-localnet
ff00::0 ip6-mcastprefix
ff02::1 ip6-allnodes
ff02::2 ip6-allrouters
```

**Název hostitele:** Jedná se o název, který jste zadali svému počítači při instalaci Linuxu. Za chvíli ho budete potřebovat. Pokud chcete, můžete ho změnit – nejprve si však o tom přečtěte další informace a změnu proveďte.

Pokud vše proběhne správně, po zadání URL ve tvaru username.localhost uvidíte výpis adresáře public_html. Veřejné zobrazování výpisů adresářů se považuje za špatnou praxi, představuje bezpečnostní riziko a obvykle je zakázáno jiným nastavením konfigurace Apache. Pro osobní web na osobním počítači používaném k vývoji a testování je však velmi užitečné. V různých podadresářích lze nastavit mnoho různých webů. Například weby Joomla 4 a Joomla 5, nástěnky, wiki a podobně. Když máte mnoho testovacích webů, je obtížné pamatovat si názvy všech podadresářů!

## Přístup k domácí síti

Pokud máte v domácí síti další počítač, pravděpodobně byste chtěli mít
přístup ke svému webu v Linuxu i z něj. Aby to fungovalo, potřebujete další
virtuální hostitel. Zkopírujte a upravte právě vytvořený:

```bash
cd /etc/apache2/sites-available
sudo cp username.localhost.conf username.conf
sudo nano username.conf
```

Změňte ServerName z username.localhost na username.hostname a
poté povolte nový virtuální web a restartujte Apache.

```bash
sudo a2ensite username
sudo apachectl restart
```

Přejděte k druhému počítači v domácí síti a upravte jeho osobní soubor hosts.
Například na Macu upravte soubor /private/etc/hosts a přidejte na jeho
konec následující řádek:

```bash
192.168.178.20 username.hostname www.username.hostname
```

Hodnota 192.168.178.20 představuje IP adresu vašeho počítače s Linuxem.

Nyní byste na druhém počítači měli mít přístup k webovému serveru na
počítači s Linuxem zadáním username.hostname do adresního řádku
prohlížeče.

## Poznámky k oddílům

Software nainstalovaný pomocí Správce balíčků Synaptic se obvykle nachází v kořenovém
adresáři Linuxu (/). Uživatelská data jsou umístěna v domovském adresáři (/home). Při
jednoduché instalaci se tyto adresáře nacházejí ve stejném fyzickém
diskovém oddílu.

Při složitější instalaci, například s možností spouštět různé
operační systémy (Windows nebo Linux) nebo různé verze téhož
operačního systému, jsou kořenový adresář a uživatelská data často
v samostatných oddílech. To umožňuje přístup ke stejným uživatelským
datům z každého operačního systému.

Je tu však jeden háček: web Joomla umístěný v adresáři /home/username potřebuje
databázová data, která se obvykle nacházejí v kořenovém adresáři, konkrétně v
/var/lib/mysql. Datový adresář MySQL/MariaDB můžete přesunout
na místo dostupné z obou operačních systémů, buď do oddílu /home,
nebo do samostatného oddílu. Tento návod popisuje, jak
změnit datový adresář MySQL
v Ubuntu a Debianu Linux. Tento postup je nutné provést pro každý operační systém,
zde se jím však nezabýváme.

*Přeložil openai.com*