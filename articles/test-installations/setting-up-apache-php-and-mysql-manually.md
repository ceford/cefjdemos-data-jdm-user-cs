<!--
{
    "source": "https://docs.joomla.org/Setting_up_Apache,_PHP_and_MySQL_manually",
    "title": "Ru\u010dn\u00ed nastaven\u00ed Apache, PHP a MySQL",
    "description": " ",
    "author": ""
}
-->

## Přehled

Zde je stručný přehled kroků k nastavení Apache, PHP a MySQL v
prostředí Windows a také odkaz na různé související nástroje pro
údržbu a práci s většinou úloh souvisejících s Joomla!.

Aby byly pokyny jasné a stručné, budeme předpokládat, že všude, kde
neuvádíme žádné explicitní pokyny, ponecháte výchozí instalační cesty
beze změny.

### Varování

Pokud již máte na počítači nainstalovaný některý z předpřipravených balíků AMP:

- Návrat k vašemu balíku AMP bude obtížný. Různé instalace, které níže
  provedeme, přepíší hodnoty registru a provedou obecné změny prostředí.
  (To platí přinejmenším pro prostředí PC/Windows.)
- Pokud potřebujete zachovat nějakou konfiguraci (Apache, MySQL nebo PHP)
  nebo data (vaše stávající webové stránky a související databáze), před
  pokusem postupovat podle těchto pokynů vytvořte řádné zálohy.

(je třeba doplnit konkrétní rady, jak výše uvedeného dosáhnout...)

## Nastavení MySQL

1. Stáhněte si <a href="https://dev.mysql.com/downloads/mysql/"
    rel="nofollow noreferrer noopener">instalační program MySQL</a>
    vhodný pro vaši platformu.
2. Spusťte instalaci a zvolte vlastní instalační cestu.
3. Proklikejte celý proces instalace a klikněte na tlačítko Dokončit.
4. Nyní se zobrazí *Průvodce konfigurací instance serveru
    MySQL*.
    1.  Ujistěte se, že je vybrána možnost *Standardní konfigurace*, a
        přejděte na tlačítko Další.
    2.  Pokud již máte MySQL nainstalované, může se zobrazit zpráva
        *Služba Windows s názvem MySQL již existuje. Tuto službu správně
        odinstalujte, nebo zvolte jiný název nové služby.* V takovém
        případě zvolte alternativní název služby.
    3.  V dalším okně zaškrtněte možnost *Zahrnout adresář Bin do
        proměnné Windows PATH*. Díky tomu budete moci z příkazového řádku
        přistupovat k různým nástrojům MySQL.
    4.  V dalším okně budete moci vytvořit heslo pro uživatele root
        MySQL, tedy uživatele s nejvyšší úrovní přístupu na vašem
        serveru.
    5.  V posledním okně se po stisknutí tlačítka *Provést* uloží všechny
        dosud nastavené změny a spustí se služba Windows pro tuto instanci.

### Poznámky

1.  Aby byly pokyny co nejpřístupnější, vynechali jsme řadu scénářů
    konfigurace vaší instance MySQL, například možnost přemístit soubory
    databáze.
2.  MySQL se ve výchozím nastavení instaluje s režimem STRICT, který může
    způsobit určité chyby při používání rozšíření nebo aplikací, jež s
    tímto režimem nepočítají.

### Zdroje pro MySQL

- <a href="https://www.heidisql.com/" class="external text"
   rel="nofollow noreferrer noopener">HeidiSQL</a> Snadno použitelná a
  rozšiřitelná plnohodnotná náhrada phpMyAdminu, která je neustále
  vyvíjena.
- <a href="https://dev.mysql.com/downloads/workbench/"
  class="external text"
  rel="nofollow noreferrer noopener">MySQL Workbench</a> Různé nástroje,
  mezi nimiž oceníte nástroj Administrator, který vám pomůže konfigurovat
  instanci MySQL. Vyžaduje
  <a href="https://dotnet.microsoft.com/en-us/" class="external text"
   rel="nofollow noreferrer noopener">rozhraní .NET</a>.
- <a href="https://www.phpmyadmin.net/" class="external text"
   rel="nofollow noreferrer noopener">phpMyAdmin</a> Výkonný webový klient
  MySQL pro správu všeho, co souvisí s MySQL.
- <a href="https://dev.mysql.com/doc/" class="external text"
   rel="nofollow noreferrer noopener">dokumentace MySQL</a>

## Nastavení Apache

1.  <a href="https://httpd.apache.org/download.cgi" class="external text"
     rel="nofollow noreferrer noopener">Stáhněte si
    instalační program</a> podle svého výběru.
2.  Spusťte průvodce instalací a procházejte jednotlivé kroky, dokud se
    nedostanete k oknu Informace o serveru. Do jednotlivých polí zadejte
    níže uvedené možnosti v uvedeném pořadí, pokud nemáte specifické
    požadavky na nastavení svého webového serveru:
    1.  localhost,
    2.  localhost a
    3.  admin@localhost
3.  Procházejte průvodcem, který nainstaluje a spustí webový server Apache
    jako službu systému Windows.
4.  Ve stavovém řádku systému Windows nyní uvidíte růžové pírko se zeleným
    tlačítkem přehrávání, které signalizuje, že Apache je spuštěný a běží.
    Ve svém prohlížeči přejděte na
    <a href="http://localhost/"
    rel="nofollow noreferrer noopener">http://localhost/</a> a měli byste
    se dostat na stránku potvrzující, že vše funguje.
5.  Nyní přejděme do umístění, kde je Apache nainstalován, což obvykle bývá
    *C:\Program Files\Apache Software
    Foundation\Apache2.2*, a projděme si různé adresáře:
    1.  *bin* – obsahuje různé binární soubory, z nichž některé jsou
        uvedeny níže. Abychom měli k těmto aplikacím, z nichž většina se
        ovládá pomocí příkazů, přístup, museli bychom přidat cestu k adresáři
        *bin* do globální proměnné PATH. To provedete kliknutím pravým
        tlačítkem na Tento počítač \> Vlastnosti \> Upřesnit \> Proměnné
        prostředí. V seznamu Systémové proměnné vyhledejte a vyberte
        proměnnou PATH, klikněte na Upravit a přidejte na konec středník,
        pokud tam ještě není, následovaný absolutní cestou k adresáři bin.
        Dialogové okno Vlastnosti systému zavřete potvrzením.
        1.  *httpd.exe* je samotný webový server Apache, který se při
            obsluze tolika současných příchozích požadavků klientů, kolik
            vyžaduje direktiva MaxClients, spouští v několika podřízených
            procesech;
        2.  *ab.exe* je nástroj pro testování výkonu dodávaný s Apachem,
            který umožňuje zjistit, jak dobře může vaše aplikace fungovat
            za jednotku času.
    2.  *conf* – složka, ve které se nacházejí různé konfigurační soubory;
        pro nás jsou nejdůležitější následující:
        1.  *httpd.conf* – v tomto souboru se nachází většina direktiv
            serveru. Pro snadný přístup byste měli typ souborů *.conf*
            přiřadit uživatelsky přívětivému editoru, tedy čemukoli jinému
            než výchozímu Poznámkovému bloku.
        2.  *extra\httpd-vhosts.conf* – obsahuje direktivy, které vám
            umožní používat místní server jako virtuálního hostitele, tedy
            provozovat na počítači několik serverů. Jedním ze scénářů použití
            je situace, kdy během vývoje chcete skutečnou doménu, na které
            pracujete, namapovat na svou místní kopii. Toho byste mohli
            dosáhnout drobnými úpravami v tomto souboru. Podrobněji to
            probereme níže.
    3.  *htdocs* – výchozí kořenový adresář webového serveru; právě sem je
        namapována adresa
        <a href="http://localhost/"
        rel="nofollow noreferrer noopener">http://localhost/</a>, tedy
        pokud ji výše v souboru *httpd.conf* nepřenastavíte.
    4.  *logs* – protokoly přístupu a chyb, které využijete při řešení
        různých problémů souvisejících se serverem nebo dokonce s aplikací.

### Zdroje týkající se Apache

- <a href="https://httpd.apache.org/docs/current/" class="external text"
   rel="nofollow noreferrer noopener">Referenční dokumentace Apache</a>

## Nastavení PHP

1.  <a href="https://windows.php.net/download/" class="external text"
     rel="nofollow noreferrer noopener">Stáhněte PHP</a>
    a zvolte obvykle VC6 x86 Thread Safe ve formátu ZIP. Jednotlivé možnosti
    souvisejí se způsobem, jakým byl zdrojový kód PHP zkompilován do binární
    podoby, a pravděpodobně se jimi prozatím nemusíte zabývat.
2.  Vytvořte ve složce C:\Program Files\\ (nebo kdekoli, kde se nachází
    adresář s programy) složku s názvem PHP.
3.  Vyhledejte stažený soubor ZIP, přesuňte jej do nově vytvořené složky
    a rozbalte jej přímo do této složky.
4.  Nyní přidejme cestu k PHP do globální proměnné PATH podle výše uvedených
    pokynů.

### Konfigurace PHP

Konfigurace spočívá v úpravě souboru *php.ini*. Ve vaší složce PHP se
již nachází ukázkový soubor pro různé scénáře. Přejmenujme
*php.ini-development* na *php.ini* a otevřeme jej v oblíbeném textovém
editoru. Mezi běžné hodnoty, které je třeba upravit, patří následující;
všechny tyto proměnné jsou v souboru *php.ini* dobře zdokumentovány.
(Upozorňujeme, že toto nastavení platí pro celý server a vztahuje se na
všechny vaše projekty.):

- *max_execution_time* – kdykoli máte skripty, které běží příliš dlouho,
  a server vrací různé neočekávané výsledky, o nichž se domníváte, že
  jsou způsobeny tím, že skript nemůže dokončit celý proces
- *memory_limit*
- *error_reporting*
- *display_errors*
- *log_errors* – proměnná, které byste měli věnovat pozornost v
  produkčním prostředí
- *upload_tmp_dir*
- *upload_max_filesize*
- *extension_dir' – abychom předešli komplikacím, určíme adresář, ve
  kterém se nacházejí následující rozšíření, odkomentováním této
  proměnné a přiřazením absolutní cesty ke složce. Celý řádek by měl
  vypadat takto*
    extension_dir = "C:\Program Files\PHP\ext"

- Sekce dynamických rozšíření obsahuje různé další moduly, které chcete
  načíst; zakomentované moduly jsou ty, které jsou dodávány s PHP a lze
  je najít v adresáři *ext* ve složce PHP. Pokud chcete některé
  aktivovat, jednoduše odstraňte komentář, jak byste měli udělat u
  následujících rozšíření:
  - php_curl.dll
  - php_gd2.dll
  - php_mbstring.dll
  - php_mysql.dll
  - php_mysqli.dll
  - php_pdo.dll
  - php_pdo_mysql.dll
  - php_xsl.dll
- session.save_path

### Konfigurace Apache pro práci s PHP

Nyní, když jsme nakonfigurovali PHP tak, aby fungovalo podle našich
představ, přejděme k Apache a proveďme totéž.

- Otevřete soubor *httpd.conf* a v sekci „Dynamic Shared Object (DSO)
  Support“ přidejte následující direktivy. (Pokud jste složku PHP umístili
  jinam, odpovídajícím způsobem změňte cestu k souboru
  php5apache2_2.dll níže.):
    LoadModule php5_module "C:/Program Files/PHP/php5apache2_2.dll"
    AddType application/x-httpd-php .php

- Do direktivy DirectoryIndex přidejte *index.php* a *index.htm* jako
  možné soubory, které se mají zobrazit při požadavku na adresář,
  například takto:
    DirectoryIndex index.html index.htm index.php

- Na konec souboru přidejte následující řádek, který určí umístění
  souboru *php.ini*
    PHPIniDir "C:/Program Files/PHP"

### Restartování a testování PHP

Jakmile provedete jakoukoli změnu v souboru *php.ini*, *httpd.conf* nebo
v jiných konfiguračních souborech, musíte Apache restartovat, aby se
změny projevily. Nyní tedy Apache restartujme pomocí nástroje Apache
Monitor, který najdete ve stavovém řádku systému Windows. Doufejme, že
se nezobrazí žádná dialogová okna a Apache Monitor bude nadále svítit
zeleně.

Nyní otestujeme, zda PHP funguje. Přejděte do kořenového adresáře
dokumentů vašeho webového serveru (ve výchozím případě
*C:\Program Files\Apache Software
Foundation\Apache2.2\htdocs*) a přidejte soubor s názvem *phpinfo.php* s
následujícím obsahem:

Tím se zobrazí stránka obsahující informace o instalaci PHP a o různých
modulech/rozšířeních, která jsou aktuálně načtena. V prohlížeči otevřete
<a href="http://localhost/phpinfo.php"

rel="nofollow noreferrer noopener">http://localhost/phpinfo.php</a>.

### Instalace a konfigurace *xdebug*

1.  V prohlížeči otevřete stránku
    <a href="https://xdebug.org/wizard" class="external text"
     rel="nofollow noreferrer noopener">Průvodce instalací Xdebugu</a>.
    Tato stránka vám pomůže najít vhodnou verzi Xdebugu.
2.  Zkopírujte celou stránku *phpinfo*, kterou jsme výše zobrazili, a
    vložte ji do textové oblasti. Poté postupujte podle uvedených pokynů
    k instalaci.

### Zdroje k XDebugu

- <a href="https://www.php.net/docs.php" class="external text"
   rel="nofollow noreferrer noopener">Příručka PHP</a>
  Vynikající a aktuální dokumentace s hodnotnými doplňujícími komentáři
  uživatelů. K dispozici jsou i verze ke stažení.
- <a href="https://xdebug.org/docs/" class="external text"
  rel="nofollow noreferrer noopener">Dokumentace Xdebugu 3</a>

*Přeložil openai.com*