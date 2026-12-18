<!--
{
    "source": "https://docs.joomla.org/J4.x:Joomla_CLI_Installation",
    "title": "Instalace Joomly pomoc\u00ed CLI",
    "description": " ",
    "author": ""
}
-->

## Úvod

CMS Joomla se obvykle instaluje prostřednictvím webového prohlížeče. Zkušení
uživatelé však mohou chtít nainstalovat Joomlu pomocí příkazů v terminálovém
rozhraní. To umožňuje rychlé nasazení více instancí Joomly.

## Systémové požadavky

Joomla vyžaduje PHP, databázi a webový server. Nejnovější informace o
podporovaném softwaru a minimálních a doporučených verzích najdete na stránce
<a href="https://manual.joomla.org/docs/next/get-started/technical-requirements/"
rel="noreferrer noopener">Technické požadavky</a>.

Instalaci lze provést dvěma různými způsoby:

1.  Ruční instalace
2.  Automatická instalace řízená skriptem

## Ruční instalace

Ruční instalace nabízí dobrou kontrolu během instalačního procesu. Každý
krok je viditelný v terminálu a v případě nesprávného zadání lze proces
přerušit pomocí `Ctrl+C`.

### Kroky, které je třeba provést

1.  Nahrajte instalační balíček ve formátu zip nebo tar na webový server.
2.  Rozbalte soubor zip nebo tar.
3.  Přejmenujte rozbalenou složku a přesuňte ji na vhodné místo v kořenu
    dokumentů webového serveru.
4.  Přejděte do složky obsahující kód Joomly a spusťte následující
    příkaz:<br>
    `php installation/joomla.php install`
5.  Budete vyzváni k zadání parametrů požadovaných pro instalaci, jak je
    uvedeno v následujícím příkladu průběhu:
```bash
php installation/joomla.php install

Install Joomla
==============

Checking system requirements...OK
Collecting configuration...

 Enter the name of your Joomla site:
 > J51
 Enter the real name of your Super User:
 > John Doe
 Set the username for your Super User account:
 > johndoe
 Set the password for your Super User account:
 >
 Enter the email address of the website Super User:
 > johndoe@example.com
 Database type. Supported: mysql, mysqli, pgsql [mysqli]:
 >
 Database host [localhost]:
 >
 Database username:
 > j4
 Database password:
 >
 Database name [joomla_db]:
 > j51
 Prefix for the database tables [u5dke_]:
 >
 Encryption for the database connection. Values: 0=None, 1=One way, 2=Two way [0]:
 >
 Relative or absolute path to the public folder []:
 >
OK
Validating DB connection...OK
Creating and populating the database...OK
Writing configuration.php and additional setup ...OK
Deleting /installation folder...OK
 [OK] Joomla has been installed
```

Po úspěšném dokončení skriptu lze nové webové stránky otevřít
ve webovém prohlížeči.

### Poznámky

*   Věnujte zadávaným údajům velkou pozornost. Ve skriptu není možné vrátit se
    zpět. Pokud jsou údaje nesprávné, je nutné skript přerušit.
*   Název vašich webových stránek Joomla se zobrazí v titulním pruhu
    administrace, proto jej udržujte krátký a nezaměnitelný. Později jej lze
    změnit.
*   Skutečné jméno hlavního uživatele lze později změnit.
*   Uživatelské jméno účtu hlavního uživatele by se mělo vyhnout názvu
    podobnému *admin*. Je potenciálně nezabezpečené, protože jej může hacker
    snadno uhodnout.
*   Heslo uživatele musí mít 12 znaků.
*   Výchozím typem databáze je *mysqli*. Podporovány jsou databáze MySQL
    (mysql) a PostgreSQL (pgsql) a kompatibilní typy, například MariaDB.
*   Hostitel databáze je téměř vždy `localhost`. IP adresa nebo název hostitele
    by se zde měly zadávat pouze v případě, že je příslušný databázový server
    nainstalován na jiném hostiteli. Uživatel terminálu však musí mít na
    vybraném hostiteli oprávnění k zápisu. Tyto informace získáte od svého
    poskytovatele internetu (ISP).
*   Uživatelské jméno databáze se obvykle liší od jména hlavního uživatele.
*   Heslo databáze pro databázi Joomly se téměř vždy liší od hesla hlavního
    uživatele.
*   Název databáze má ve výchozím nastavení hodnotu `joomla_db`, často se však
    používají i jiné názvy.
*   Předpona tabulek databáze je nastavena na náhodný výběr pěti znaků. Tato
    hodnota se používá k oddělení tabulek Joomly od ostatních tabulek
    obsažených v databázi, pokud ji používají i jiné aplikace.
*   Nastavení šifrování databázového připojení se používá jen zřídka. Pokud vám
    váš poskytovatel internetu nedoporučí jinak, ponechte tuto hodnotu na
    výchozím nastavení [0].

## Automatická instalace řízená skriptem

Instalaci Joomly řídí soubor *joomla.php*, který se po rozbalení balíčku Joomly
nachází v podsložce *installation*. Libovolný programovací jazyk, který
umožňuje volání a spouštění souborů PHP, vám umožní vytvořit skript
automatizující potřebné přípravy a samotnou instalaci pomocí vlastních
proměnných. Seznam parametrů lze získat následujícím příkazem:
```bash
php installation/joomla.php help install
```

Zde je příklad shellového skriptu s názvem jinstall.sh umístěného v kořenové
složce Joomly vytvořené pro jednoduchou instalaci Joomly:
```
#!/bin/bash

php installation/joomla.php install \
--site-name=SITE-NAME \
--admin-user=ADMIN-USER \
--admin-username=ADMIN-USERNAME \
--admin-password=ADMIN-PASSWORD \
--admin-email=johndoe@example.com \
--db-type=mysqli \
--db-host=localhost \
--db-user=j51 \
--db-pass=Garbage1n0ut \
--db-name=j51 \
--db-prefix=xyz12_ \
--db-encryption=0 \
--public-folder=j51
```

Po nastavení oprávnění na hodnotu 700 lze skript snadno zavolat z příkazového
řádku pomocí `./jinstall.sh` a Joomla se nainstaluje doslova během okamžiku.
Skript bylo možné upravit a změnit hodnoty zástupných symbolů, případně je lze
změnit později po přihlášení do administrace.

Pokud použijete tento postup, nezapomeňte skript jinstall.sh odstranit nebo
jej přesunout mimo strom webu, abyste jej mohli později použít jinde. Složka
installation se na konci instalačního procesu odstraní. Druhé spuštění skriptu
jinstall.sh proto nebude fungovat.
*Přeložil openai.com*