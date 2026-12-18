<!--
{
    "source": "https://docs.joomla.org/J4.x:Article_Check-out_and_Check-in",
    "title": "\u010cl\u00e1nek: Uvoln\u011bn\u00ed",
    "description": " ",
    "author": ""
}
-->

## Úvod

Mnoho webů Joomla má více uživatelů s oprávněním upravovat
články. Aby se zabránilo tomu, že se dva uživatelé pokusí upravovat
stejný článek současně, má každý článek databázové pole
**checked_out**, které označuje, zda se právě používá. Nastaví se při
otevření článku k úpravám a zruší se při zavření formuláře úprav pomocí
tlačítek *Uložit a zavřít* nebo *Zavřít*.

Někdy není formulář úprav článku správně zavřen, například použitím
tlačítka Zpět v prohlížeči nebo vypršením uživatelské relace. V takovém
případě zůstane pole checked_out nastavené. V seznamech článků je to
označeno malou ikonou visacího zámku. Ikona visacího zámku se také
zobrazuje na místě, kde by měl být odkaz pro úpravy při přihlášení
k webu ve frontendu.

Pro obnovení běžného provozu je nutné uzamčené položky uvolnit.

## Uvolnění článku

K uvolnění článku je k dispozici několik způsobů.

- Pokud jste byli poslední osobou, která článek upravovala, budete moci
  článek upravovat z backendu nebo frontendu bez nutnosti jeho uvolnění.
- Kontaktujte poslední osobu, která článek upravovala, a ověřte, zda je
  s jeho úpravami hotová. Když umístíte kurzor nad visací zámek, místní
  nápověda zobrazí jméno uživatele, který článek uzamkl.
- Pokud jste superuživatel nebo administrátor, můžete kliknutím na ikonu
  visacího zámku tuto jednu položku uvolnit.
- Můžete také vybrat několik článků a použít položku *Uvolnit* z nabídky
  tlačítka *Akce* na panelu nástrojů.
- Pokud nemůžete položku uvolnit sami, požádejte superuživatele nebo
  administrátora, aby to provedl.

## Globální uvolnění

Pokud jste superuživatel nebo administrátor, můžete pomocí nástroje
Globální uvolnění vybrat položky, které mají být uvolněny.

Tento nástroj používejte velmi opatrně, zejména v prostředí s více
uživateli. Uvolní všechny dříve uzamčené položky bez ohledu na to, zda
jste je uzamkli vy, nebo někdo jiný. Možným nežádoucím důsledkem může
být, že na stejném dokumentu začne pracovat více editorů. V takovém
případě se jako finální kopie uloží verze toho, kdo jako poslední klikne
na tlačítko Uložit.

Měli byste také vědět, že pole **checked_out** obsahuje mnoho dalších
rozšíření. Například moduly a kategorie lze uzamknout k úpravám a
omylem je v tomto stavu ponechat.

V nabídce administrace:

- Vyberte **Ovládací panel → Domovská stránka → Globální uvolnění** nebo
  **Systém → panel Údržba → Globální uvolnění**.
- Seznam zobrazuje počet uzamčených položek.

![Stránka globálního uvolnění](../../../cs/images/articles/article-check-in/01-global-checkin.png)

- V seznamu databázových tabulek zaškrtněte políčko u typu položek, které
  mají být uvolněny.
- Na panelu nástrojů vyberte *Uvolnit*.

Všechny uzamčené položky v dané tabulce budou uvolněny.

## Tabulky s polem checked_out

Pomocí tohoto dotazu v phpMyAdmin můžete zjistit, které tabulky mají
sloupec checked_out:

    SELECT DISTINCT TABLE_NAME FROM INFORMATION_SCHEMA.COLUMNS WHERE COLUMN_NAME IN ('checked_out') AND TABLE_SCHEMA='j423sd';

Výsledek by měl vypadat takto:

    TABLE_NAME
    bi2hb_banner_clients
    bi2hb_banners
    bi2hb_categories
    bi2hb_contact_details
    bi2hb_content
    bi2hb_extensions
    bi2hb_fields
    bi2hb_fields_groups
    bi2hb_finder_filters
    bi2hb_menu
    bi2hb_modules
    bi2hb_newsfeeds
    bi2hb_scheduler_tasks
    bi2hb_tags
    bi2hb_update_sites
    bi2hb_user_notes
    bi2hb_workflow_stages
    bi2hb_workflow_transitions
    bi2hb_workflows

*Přeložil openai.com*