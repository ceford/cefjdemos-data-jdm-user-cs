<!--
{
    "source": "https://docs.joomla.org/J5.x:Schema_org",
    "title": "Schema.org \u2013 BlogPosting",
    "description": " ",
    "author": ""
}
-->

## Účel

Typ schématu BlogPosting je určen pro články vytvořené pro blog, aby vyhledávače lépe porozuměly příspěvku na blogu a zobrazovaly relevantní informace. Další informace najdete v [typu schématu BlogPosting](https://schema.org/BlogPosting) Schema.org. Pro webové stránky s blogem existuje samostatný [typ schématu Blog](https://schema.org/Blog), který však v Joomle zatím není implementován.  

Schéma poskytuje vyhledávačům informace, jako jsou:

- Obrázek: Úvodní obrázek příspěvku na blogu
- Nadpis: Název příspěvku na blogu
- Popis: Stručný krátký popis příspěvku na blogu
- Autor
    - Typ: Vyberte mezi organizací nebo osobou
    - Název: Název organizace nebo osoby, která je autorem příspěvku na blogu
    - URL: Webová adresa organizace nebo osoby, která je autorem příspěvku na blogu
    - E-mail: E-mailová adresa organizace nebo osoby, která je autorem příspěvku na blogu
    - Adresa
        - Lokalita: Město, provincie nebo lokalita organizace či osoby, která je autorem příspěvku na blogu
        - PSČ: Poštovní směrovací číslo organizace či osoby, která je autorem příspěvku na blogu
        - Adresa ulice: Uliční adresa organizace či osoby, která je autorem příspěvku na blogu
- Datum zveřejnění: Datum, kdy byl příspěvek na blogu zveřejněn, jehož autorem je uvedený autor
- Datum změny: Datum, kdy byl příspěvek na blogu upraven, jehož autorem je uvedený autor
- Obecné pole: Slouží k definování vlastních vlastností, které nejsou definovány ve výchozím formuláři

Otevřete formulář pro úpravu článku a výběrem karty Schéma zvolte typ schématu a nastavte údaje pro daný typ. Pokud typ schématu není v seznamu, může být jeho plugin deaktivován. Hodnoty, které je třeba zadat do jednotlivých polí, jsou většinou samovysvětlující.

Část *Obecné pole* umožňuje zadat dvojice *Název* a *Hodnota* spolu s výchozími poli.

## Ukázkový snímek obrazovky

Níže je uveden příklad schématu BlogPosting ve formuláři pro úpravu článku.

![Formulář pro úpravu schématu BlogPosting](../../../cs/images/schemas/blogposting/01-edit-schema-blogposting.png)

*Přeložil openai.com*