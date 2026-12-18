<!--
{
    "source": "https://docs.joomla.org/J3.x:Adding_custom_fields",
    "title": "V\u00edcejazy\u010dn\u00e9 weby",
    "description": " ",
    "author": ""
}
-->

## Úvod

Pokud máte vícejazyčný web, můžete zobrazovat názvy a popisy polí a
skupin polí v jazyce uživatele. Postupujte takto:

1. Definujte název a popis skupiny polí jako jazykové konstanty.
2. Definujte název a popis pole jako jazykové konstanty.
3. Nastavte tyto jazykové konstanty jako přepsání pro každý z vašich jazyků.

V následujícím příkladu jsou vytvořeny skupina polí Kontakt a pole pro osobní
preference kontaktu. Skupina polí se jmenuje Oblíbené a příkladové pole se
jmenuje Auto. Je zřejmé, že lze přidat další pole pro jiné oblíbené věci,
například jídlo nebo filmy.

Pro použití tohoto příkladu se předpokládá, že jste nastavili vícejazyčný web
podle popisu v tutoriálu [Vícejazyčné weby](jdocmanual?article=user/languages/setup-a-multilingual-site).

## Jazykové konstanty

Jazykové konstanty jsou zástupné symboly, které jsou při vykreslování stránky
nahrazeny jazykovými hodnotami. Konstanty a jejich hodnoty jsou uloženy
v jazykových souborech, jako jsou JPATH_SITE/languages/en-GB/com_contact.ini a
JPATH_SITE/administrator/languages/en-GB/com_contact.ini, pro frontend a
backend. Podle konvence začíná většina jazykových konstant názvem rozšíření
psaným velkými písmeny, například COM_CONTACT_...

Přepsání jazyka jsou uživatelem definované náhrady existujících jazykových
konstant a hodnot nebo zcela nové konstanty a hodnoty, jako v tomto příkladu.
Všechna jsou uložena v jednotlivých souborech, jeden pro stránky webu a druhý
pro stránky administrace:
```
SITE_ROOT/language/overrides/en-GB.override.ini
SITE_ROOT/administrator/language/overrides/en-GB.override.ini
```

Je důležité, aby byly nové uživatelem definované jazykové konstanty jedinečné,
aby nedošlo k přepsání existujících konstant. Například:

COM_CONTACT_CUSTOM_FIELDGROUP_FAVOURITES="Favourites"
COM_CONTACT_CUSTOM_FIELDGROUP_FAVOURITES_DESCRIPTION="Favourite car, film, etc."
COM_CONTACT_CUSTOM_FIELD_FAVOURITE_CAR="Favourite Car"
COM_CONTACT_CUSTOM_FIELD_FAVOURITE_CAR_DESCRIPTION="Sometimes used as a security question"

Pokud je v syntaxi jazykového souboru chyba, nebude načten a všechny konstanty
v něm se mohou zobrazit na výstupních stránkách. Upozorňujeme také, že soubor
je seřazen podle abecedy.

## Definování přepsání

Je důležité vytvořit přepsání pro angličtinu (GB). Joomla nejprve načte
překladové soubory en-GB a poté přepíše hodnoty vybraným jazykovým souborem.
Tím se zajistí, že uživatelé nikdy neuvidí textovou konstantu. Pokud přeložená
hodnota chybí, ve výstupu se zobrazí angličtina. Vypadá to zvláštně, ale je to
lepší než zobrazit poměrně dlouhou konstantu, která obvykle naruší rozvržení.

V nabídce administrace:

* Vyberte **Systém / Panel správy / Přepsání jazyka**
* V seznamu *Vybrat jazyk a klienta* vyberte **English (United Kingdom) - Site**
* Na panelu nástrojů vyberte tlačítko **Nový**.
* Do pole **Jazyková konstanta** zadejte *COM_CONTACT_CUSTOM_FIELDGROUP_FAVOURITES*
* Do pole **Text** zadejte hodnotu *Favourites*
* Zaškrtněte políčko **Pro obě umístění**. Tím se vytvoří přepsání pro stránky webu i administrace.
* V rozevíracím seznamu *Uložit * Zavřít* vyberte **Uložit a nový**.
* Opakujte pro každou z dalších požadovaných konstant.
* Po uložení poslední položky vyberte **Zavřít**.
* Opakujte pro každý z nainstalovaných jazyků.

Následující snímek obrazovky ukazuje příklad vytvoření přepsání německé
jazykové konstanty.

![Vytvoření přepsání v němčině](../../../en/images/fields/adding-custom-fields-multilingual-sites/01-fields-overrides-creation-de.png)

## Definování skupiny polí

V nabídce administrace:

* Vyberte položku nabídky **Komponenty / Kontakty / Skupiny polí**.
* Na panelu nástrojů vyberte tlačítko **Nový**.
* Do pole Název zadejte konstantu COM_CONTACT_CUSTOM_FIELDGROUP_FAVOURITES
* Do pole Popis zadejte konstantu COM_CONTACT_CUSTOM_FIELDGROUP_FAVOURITES_DESCRIPTION
* Na panelu nástrojů vyberte **Uložit a zavřít**.

## Definování pole

Pro výběr oblíbeného auta můžete nabídnout rozevírací seznam vozů, který
definujete, nebo rozevírací seznam vozů získaný z databázové tabulky, případně
seznam přepínačů s popisky, které definujete. V tomto případě jednoduché textové
pole umožní zadat libovolnou značku a model automobilu z celé historie
automobilového průmyslu.

V nabídce administrace:

* Vyberte položku nabídky **Komponenty / Kontakty / Pole**.
* Na panelu nástrojů vyberte tlačítko **Nový**.
* Do pole Název zadejte konstantu COM_CONTACT_CUSTOM_FIELD_FAVOURITE_CAR
* V poli Typ vyberte **Text (text)**, pokud již není vybrán.
* Do pole Popis zadejte konstantu COM_CONTACT_CUSTOM_FIELD_FAVOURITE_CAR_DESCRIPTION
* V poli **Skupina polí** (vpravo) vyberte vytvořenou skupinu polí.
* Na panelu nástrojů vyberte **Uložit a zavřít**.

## Úprava kontaktu

Při výběru angličtiny před přihlášením správce by měl formulář pro zadávání údajů o kontaktu obsahovat kartu s anglickým názvem vaší skupiny polí a pole v této skupině by také měla obsahovat anglické hodnoty.

![Zadávání údajů v angličtině](../../../en/images/fields/adding-custom-fields-multilingual-sites/02-fields-overrides-entry.png)

Při výběru němčiny před přihlášením správce byste měli vidět německé překlady vašich jazykových konstant:

![Zadávání údajů v němčině](../../../en/images/fields/adding-custom-fields-multilingual-sites/03-fields-overrides-entry-de.png)

Upozornění: překlad pomocí translate.google.co.uk!

## Zobrazení kontaktu

V angličtině:

![Zobrazení údajů v angličtině](../../../en/images/fields/adding-custom-fields-multilingual-sites/04-fields-overrides-display.png)

A v němčině:

![Zobrazení údajů v němčině](../../../en/images/fields/adding-custom-fields-multilingual-sites/05-fields-overrides-display-de.png)

*Přeloženo openai.com*