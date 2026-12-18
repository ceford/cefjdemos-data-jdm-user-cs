<!--
{
    "source": "https://docs.joomla.org/J4.x:Fix_%22Database_Table_Structure_NOT_Up_to_Date%22_before_Update",
    "title": "Struktura datab\u00e1zov\u00fdch tabulek",
    "description": " ",
    "author": ""
}
-->

## Hlášené chyby

Před zahájením procesu aktualizace Joomla! musí být struktura databázových
tabulek aktuální. Pokud tomu tak není, *Kontrola před aktualizací Joomla*
zobrazí upozornění.

Když však přejdete do **Systém → Údržba → Databáze**, není k dispozici
žádná položka. Tento problém byl hlášen v několika verzích Joomla! 4.x.

## Příčina

Problém je způsoben prázdnou tabulkou `#__schemas` v databázi. K tomu
pravděpodobně dochází v případě, že instance Joomla! nebyla nainstalována
oficiálním instalačním programem Joomla!, ale pomocí vlastního skriptu, který
nevyplnil všechna požadovaná data.

## Jak problém opravit

Tento problém můžete opravit přidáním chybějící hodnoty do tabulky. Pomocí
phpMyAdmin (nebo jiného databázového klienta) přejděte do tabulky
`#__extensions`. Vyhledejte `name='files_joomla'` a poznamenejte si hodnotu
extension_id (v našem případě *211*).

Dále potřebujete zjistit nejnovější nainstalovaný SQL skript. Přejděte do
`administrator/components/com_admin/sql/updates/mysql` a zjistěte název
souboru s nejvyšší verzí. V tomto příkladu předpokládejme, že
*4.0.3-2021-09-05.sql* je název souboru s nejvyšší verzí. Nyní jej musíte
přidat jako druhou hodnotu do dotazu INSERT:

    INSERT INTO `#__schemas` (`extension_id`, `version_id`) VALUES
    (211, '4.0.3-2021-09-05');

nebo pro PostgreSQL:

    INSERT INTO "#__schemas" ("extension_id", "version_id") VALUES
    (211, '4.0.3-2021-09-05');

Před spuštěním příkazů nahraďte `#__` prefixem své databáze.

Poté v nabídce administrátora přejděte do
**Systém → Údržba → Databáze** a opravte tabulky.

Aktualizace by nyní měla proběhnout podle očekávání.

*Přeložil openai.com*