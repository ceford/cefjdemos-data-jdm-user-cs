<!--
{
    "source": "https://docs.joomla.org/J3.x:Adding_custom_fields",
    "title": "Pole seznamu",
    "description": " ",
    "author": ""
}
-->

## Účel

Typ pole seznamu poskytuje rozevírací seznam nebo seznam s vlastním
definováním položek. Pokud má pole uloženou hodnotu, vybere se při prvním
načtení stránky. Pokud ne, vybere se výchozí hodnota (pokud existuje).

## Vytvoření pole

Speciální možnosti tohoto pole jsou:

- **Více položek** Umožňuje vybrat více hodnot. Pokud je nastaveno na *Ne*, zobrazí
se v seznamu jedna položka. Pokud je nastaveno na *Ano*, zobrazí se tři položky. Seznam
se posouvá a umožňuje vybrat jednu nebo více položek.
- **Hodnoty seznamu** Přidejte požadované položky a pomocí ikony pro přetažení změňte jejich
pořadí. Začněte seznamem, jehož Text je nastaven na *- Vybrat -* a Hodnota je prázdná. Tím
vznikne prázdná výchozí hodnota, takže tento seznam nebude v článku zobrazen.
- **Třída pole** Nastavte na *w-auto*, aby byl seznam právě tak široký, jak je potřeba pro jeho
popisky.

![Vytvoření pole seznamu](../../../cs/images/fields/adding-custom-fields-list-field/01-fields-list-edit.png)

**Poznámka:** V tomto příkladu je zahrnutí typu pole v názvu určeno pouze pro
účely demonstrace. Ve vlastních názvech polí jej vynechte.

## Zadávání dat

Jednoduše vyberte položku ze seznamu nebo více položek, pokud je možnost *Více položek* nastavena na *Ano*.

![Zadávání dat do pole seznamu](../../../cs/images/fields/adding-custom-fields-list-field/02-fields-list-data-entry.png)

## Zobrazení dat

Následující snímek obrazovky webu ukazuje pole zobrazené v článku. Za
umístění pole odpovídá možnost *Automatické zobrazení* a za návrh pole
odpovídá vaše šablona.

Výstupem je jedna položka nebo seznam oddělený čárkami.

![Zobrazení pole seznamu na webu](../../../cs/images/fields/adding-custom-fields-list-field/03-fields-list-site.png)

*Přeložil openai.com*