<!--
{
    "source": "https://docs.joomla.org/Unable_to_connect_to_the_database",
    "title": "P\u0159ipojen\u00ed k datab\u00e1zi",
    "description": " ",
    "author": ""
}
-->

## Chyba nemožnosti připojení

Pokud se během instalace zobrazí chyba „**Nelze se připojit k databázi**“, ověřte, zda jste správně zadali údaje databáze MySQL/MariaDB. **Instalační** skript vám nedovolí pokračovat, dokud nebudou údaje správné.

Upozorňujeme, že se neočekává, že během instalace vytvoříte uživatele databáze a heslo. Musí být vytvořeny předem.

Pokud k chybě dojde po přesunutí webu k jinému poskytovateli hostingu, zkontrolujte následující položky v souboru *configuration.php*. Běžné nastavení databáze je následující:

    public $dbtype = 'mysqli';
    public $host = 'localhost';
    public $user = 'yourdbuser';
    public $password = 'yourdbpassword';
    public $db = 'yourdbname';
    public $dbprefix = 't6q6i_';

Pokud k chybě dojde na webu, který dosud fungoval, existuje několik možných důvodů, někdy dočasných a někdy náhodných.

## Nejčastější chyby

1.  Někdy se tato zpráva zobrazí, pokud na vašem serveru přestala běžet služba MySQL/MariaDB. Správce vašeho serveru mohl MySQL/MariaDB dočasně vypnout kvůli údržbě. Za takových okolností bude váš web pravděpodobně brzy opět dostupný.
2.  Uživatel databáze byl odstraněn. Pokud tomu tak je, budete muset znovu vytvořit uživatele databáze se stejným uživatelským jménem a heslem, jaké byly nastaveny při první instalaci Joomly. K provedení této akce použijte ovládací panel své domény nebo kontaktujte správce serveru.
3.  Uživatelské jméno nebo heslo databáze se změnilo.

*Přeloženo openai.com*