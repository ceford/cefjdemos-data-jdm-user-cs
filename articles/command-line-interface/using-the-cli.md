<!--
{
    "source": "https://docs.joomla.org/J4.x:Using_the_CLI",
    "title": "Pou\u017e\u00edv\u00e1n\u00ed CLI",
    "description": " ",
    "author": ""
}
-->

## Rozhraní příkazového řádku (CLI)

Pokud máte přístup k terminálu serveru, na kterém běží váš web, můžete
k provádění běžných úloh používat CLI Joomla, aniž byste potřebovali
přihlašovací údaje uživatele Joomla. I bez přístupu k terminálu, například
u některých účtů na sdíleném hostingu, můžete příkazy CLI spouštět pomocí
úloh cron. Příkazy CLI jsou často rychlejší nebo pohodlnější než jejich
protějšky prováděné prostřednictvím rozhraní administrátora Joomla (nebo
cPanelu). Zálohování webu a nastavení webu do režimu offline/online jsou
příklady úloh, u kterých můžete dát přednost použití CLI.

Jádro Joomla obsahuje přibližně 30 užitečných příkazů a další můžete přidat
pomocí rozšíření. Můžete například načítat externí data, jako jsou data
geolokace nebo směnných kurzů, pro vlastní komponentu.

## Používání CLI

CLI se používá vyvoláním spustitelného souboru php z příkazového řádku. Ten
se často liší od souboru používaného webovým serverem, například Apache. Pokud
používáte úlohu cron, možná budete muset zadat úplnou cestu ke spustitelnému
souboru php, například takto:

    /usr/local/bin/php /home/username/public_html/[optional subfolder]/cli/joomla.php

Jinak při použití příkazového řádku terminálu přejděte do adresáře cli Joomla
a začněte spuštěním příkazu bez parametrů:

    cd /home/username/public_html/[optional subfolder]/cli
    php joomla.php

![Seznam příkazů](../../../en/images/command-line-interface/using-the-cli/01-cli-command-list.png)

A vyzkoušejte některé příkazy nápovědy, abyste se seznámili s tím, co můžete
očekávat:

    php joomla.php help
    php joomla.php list
    php joomla.php help cache:clean
    php joomla.php help config:get

Jednotlivé popisy nápovědy a řetězce použití jsou pevně zakódovány
v souborech knihovny Console nebo v pluginech třetích stran.

Vyzkoušejte některé jednoduché akční příkazy:

    php joomla.php config:get debug
    php joomla.php cache:clean
    php joomla.php site:down
    php joomla.php site:up

## Možnosti

Pokud voláte příkazy z cronu, nemusíte chtít zobrazovat žádný výstup:

    php joomla.php -q cache:clean

Všimněte si, že možnosti mohou používat mezeru nebo znak =, ale proměnné
musí používat znak =:

    php joomla.php session:gc --application administrator
    php joomla.php session:gc --application=administrator

    php joomla.php config:set debug=true

## Příkazy

Stručné vysvětlení jednotlivých základních příkazů.

### Mezipaměť

Vymaže prošlé položky ze systémové mezipaměti:

    php joomla.php cache:clean --help
    php joomla.php cache:clean

![Výstup vyčištění mezipaměti](../../../en/images/command-line-interface/using-the-cli/02-cli-cache-clean.png)

php joomla.php cache:clean expired

![Výstup vyčištění prošlé mezipaměti](../../../en/images/command-line-interface/using-the-cli/03-cli-cache-clean-expired.png)

### Konfigurace

Získání nebo nastavení konfigurační proměnné, jedné z proměnných v
configuration.php nebo skupiny proměnných. Platné skupiny jsou db, session,
mail,

    php joomla.php config:get debug --help
    php joomla.php config:get debug

![Výstup získání konfigurace debug](../../../en/images/command-line-interface/using-the-cli/04-cli-get-debug.png)

php joomla.php config:set debug=true

![Výstup nastavení konfigurace](../../../en/images/command-line-interface/using-the-cli/05-cli-set-debug.png)

php joomla.php config:get --group session

![Výstup získání skupiny konfigurace session](../../../en/images/command-line-interface/using-the-cli/06-cli-config-get-group-session.png)

### Jádro

Vyhledání aktualizací nebo aktualizace Joomla.

    php joomla.php core:check-updates --help
    php joomla.php core:check-updates

![Výstup kontroly aktualizací jádra](../../../en/images/command-line-interface/using-the-cli/07-cli-check-updates.png)

php joomla.php core:update --help
    php joomla.php core:update

![Výstup aktualizace jádra](../../../en/images/command-line-interface/using-the-cli/08-cli-core-update.png)

### Databáze

Export nebo import databáze. Můžete exportovat nebo importovat všechny
tabulky nebo vybranou tabulku. Tuto funkci nepoužívejte k importu všech
tabulek vícejazyčného webu. Existuje problém, který by mohl úplně zastavit
fungování Chytrého vyhledávání.

    php joomla.php database:export --help
    php joomla.php database:export --table f4rc2_banners --folder /home/username/tmp/mydb (one table)
    php joomla.php database:export --folder /home/username/tmp/mydb (all tables)

    php joomla.php database:import --help
    php joomla.php database:import --table /home/username/tmp/mydb/f4rc2_banners (one table)
    [ERROR] The /home/username/tmp/mydb/f4rc2_banners.xml file does not exist.
    php joomla.php database:import --folder /home/username/tmp/mydb (all tables in this folder)

### Rozšíření

Seznam, vyhledávání, instalace nebo odstranění rozšíření.

    php joomla.php extension:list --help
    php joomla.php extension:list
    php joomla.php extension:list --type component
    php joomla.php extension:list --type file
    php joomla.php extension:list --type language
    php joomla.php extension:list --type library
    php joomla.php extension:list --type module
    php joomla.php extension:list --type package
    php joomla.php extension:list --type plugin
    php joomla.php extension:list --type template

    php joomla.php extension:discover --help
    php joomla.php extension:discover
    php joomla.php extension:discover:list
    php joomla.php extension:discover:install --eid=

    php joomla.php extension:install --help
    php joomla.php extension:install --path=
    php joomla.php extension:install --url=

    php joomla.php extension:remove --help
    php joomla.php extension:remove

### Vyhledávání

Vyprázdní a znovu sestaví index (filtry vyhledávání zůstanou zachovány).

    php joomla.php finder:index --help
    php joomla.php finder:index
    php joomla.php finder:index purge

![Výstup vyprázdnění indexu vyhledávání](../../../en/images/command-line-interface/using-the-cli/09-cli-finder-index-purge.png)

### Plánovač

Vypíše seznam naplánovaných úloh, změní jejich stav nebo je spustí.

    php joomla.php scheduler:list --help
    php joomla.php scheduler:list

    php joomla.php scheduler:state --help
    php joomla.php scheduler:state (interactive prompt for task id)

    php joomla.php scheduler:run --help
    php joomla.php scheduler:run --id ID
    php joomla.php scheduler:run --all

### Relace

Provede úklid relací.

    php joomla.php session:gc --help
    php joomla.php session:gc
    php joomla.php session:gc --application administrator

    php joomla.php session:metadata:gc --help
    php joomla.php session:metadata:gc

### Web

Přepne web do režimu offline nebo online.

    php joomla.php site:down --help
    php joomla.php site:down

    php joomla.php site:up --help
    php joomla.php site:up

### Aktualizace

Vyhledá čekající aktualizace rozšíření. Odstraní staré soubory, které měly
být odstraněny během aktualizace Joomly.

    php joomla.php update:extensions:check --help
    php joomla.php update:extensions:check

    php joomla.php update:joomla:remove-old-files --help
    php joomla.php update:joomla:remove-old-files

![Výstup odstranění starých souborů při aktualizaci Joomly](../../../en/images/command-line-interface/using-the-cli/10-cli-update-remove-old-files.png)

### Uživatel

Vypíše seznam uživatelů a umožňuje jejich správu.

    php joomla.php user:list --help
    php joomla.php user:list

    php joomla.php user:add --help
    php joomla.php user:add --username cinderella --name Cinderella --email cinders@localhost --usergroup Manager (prompt for password)
    php joomla.php user:add (prompts for data)

![Výstup přidání uživatele s výzvami](../../../en/images/command-line-interface/using-the-cli/11-cli-add-user.png)

php joomla.php user:addtogroup --help
    php joomla.php user:addtogroup (prompts for data)
    php joomla.php user:addtogroup --usernam=cinderella --group=Manager

    php joomla.php user:removefromgroup --help
    php joomla.php user:removefromgroup (prompts for data)
    php joomla.php user:removefromgroup --usernam=cinderella --group=Manager

    php joomla.php user:reset-password --help
    php joomla.php user:reset-password (prompts for data)
    php joomla.php user:reset-password --username=cinderella (prompts for password)

    php joomla.php user:delete --help
    php joomla.php user:delete (prompts for username)
    php joomla.php user:delete --username=cinderella (prompts for confirmation - y to confirm)

*Přeložil openai.com*