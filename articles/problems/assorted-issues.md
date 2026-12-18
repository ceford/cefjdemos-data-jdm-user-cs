<!--
{
    "source": "https://docs.joomla.org/J4.x:Assorted_Issues",
    "title": "R\u016fzn\u00e9 probl\u00e9my",
    "description": " ",
    "author": ""
}
-->

## Problém s přesměrováním po aktualizaci na verzi 4.0.6

To je chyba! Řádek 243 v souboru *plugins/system/redirect/redirect.php*:

       $db->updateObject('#__redirect_links', $redirect, 'id');

by měl být

       $this->db->updateObject('#__redirect_links', $redirect, 'id');

## Stránka se zobrazuje bez stylů

Možná příčina: Sekce gzip v souboru *.htaccess* komprimuje již
komprimované soubory CSS a JavaScript.

Prohlédněte si tuto část souboru *.htaccess*:

    ## These directives are only enabled if the Apache mod_headers module is enabled.
    ## This section will check if a .gz file exists and if so will stream it
    ##     directly or fallback to gzip any asset on the fly
    ## If your site starts to look strange after enabling this, and you see
    ##     ERR_CONTENT_DECODING_FAILED in your browser console network tab,
    ##     then your server is already gzipping css and js files and you don't need this
    ##     block enabled in your .htaccess

    ...

Pokud je přítomna, zakomentujte ji nebo odstraňte.

## Seznam modulů webu je prázdný

Možná příčina: Vyrovnávací paměť pro řazení MySQL může být příliš malá.

V phpMyAdmin přejděte na **Domů **→** Proměnné **→** Velikost vyrovnávací paměti pro řazení**.

Měla by mít alespoň 256 K a nejlépe 512 K. U některých poskytovatelů
sdíleného hostingu může být nastavena na 128 K. Požádejte poskytovatele hostingu o její zvýšení.

## Aktualizace po aktualizaci na verzi 4.0.4 selhává

Příčina: zásadní změna postupu aktualizace, která se týká malého
počtu uživatelů.

V souboru *.htaccess* vyhledejte tento řádek:

    RewriteRule ^administrator/components/com_joomlaupdate/restore\.php$ - [L]

Změňte jej na:

    RewriteRule ^administrator\/components\/com_joomlaupdate\/extract\.php$ - [L]

Další informace naleznete v článku:

<a
href="https://www.joomla.org/announcements/release-news/5850-changes-to-update-process-that-you-need-to-be-aware-of.html"
rel="noreferrer noopener">Změny
postupu aktualizace, o kterých byste měli vědět</a>

## Články jsou viditelné v databázi a na webu, ale nejsou viditelné v administraci

K tomu dochází, když jsou články importovány přímo do databáze, což
fungovalo správně v Joomla 3, ale ne v Joomla 4. Řešení jednoho uživatele
je následující:

    I imported articles directly in the database into the #__content table like I often did in Joomla 3.
    However in Joomla 4 they were not visible.

    In Content > Categories, the category item counters counted the imported articles.
    But they were not visible in Content > Articles.

    I solved it by creating the necessary references in the #__workflow_associations table for each imported article:
    item_id = article ID, stage_id = 1 and extension = com_content.article.

Řešení od jiného uživatele:

Tento dotaz by měl problém vyřešit. Nahraďte \#\_\_ vlastní předponou
databáze.

Tento dotaz zabrání duplicitním položkám v tabulce přidružení pracovního postupu

    INSERT INTO #__workflow_associations (item_id, stage_id, extension) 
    SELECT c.id as item_id, '1', 'com_content.article' FROM #__content AS c 
    WHERE NOT EXISTS (SELECT wa.item_id FROM #__workflow_associations AS wa WHERE wa.item_id = c.id);

*Přeložil openai.com*

