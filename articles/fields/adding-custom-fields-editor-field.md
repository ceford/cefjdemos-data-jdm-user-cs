<!--
{
    "source": "https://docs.joomla.org/J3.x:Adding_custom_fields",
    "title": "Pole editoru",
    "description": " ",
    "author": ""
}
-->

## Účel

Pole editoru umožňuje zadávání dat WYSIWYG pro některý obsah související s článkem
kromě hlavního obsahu.

## Vytvoření pole

Speciální možnosti tohoto pole jsou

- **Tlačítka** Zobrazí nebo skryje rozevírací seznam Obsah CMS. U doplňujícího
textu článku nemusí být vhodné zobrazovat některá nebo všechna tlačítka v
seznamu. Výchozí nastavení pluginu je Skrýt.
- **Skrýt tlačítka** Pokud je u možnosti *Tlačítka* nastavena hodnota *Ano* nebo
je výchozím nastavením pluginu *Zobrazit*, skryje vybraná tlačítka v rozevíracím
seznamu Obsah CMS.
- **Šířka a výška** Hodnoty zahrnují prostor zabraný panelem nástrojů editoru,
proto je pravděpodobně nejlepší ponechat je zpočátku prázdné.
- **Šířka** Hodnota šířky určuje šířku editoru WYSIWYG v % nebo pixelech.
Výchozí hodnota je 100 %.
- **Výška** Hodnota výšky určuje výšku editoru WYSIWYG v pixelech. Výchozí
hodnota je 250 px. Hodnotu lze zadat jako zlomek výšky zobrazované oblasti,
například 50vh.
- **Filtr** Umožňuje systému ukládat určité značky HTML nebo nezpracovaná data.

![Vytvoření pole editoru](../../../cs/images/fields/adding-custom-fields-editor-field/01-fields-editor-edit.png)

**Poznámka:** V tomto příkladu je uvedení typu pole v názvu pouze pro účely
demonstrace. Ve vlastních názvech polí je vynechte.

## Zadávání dat

Ve formuláři úprav článku je doplňkové pole editoru podobné hlavnímu poli
editoru obsahu.

![Zadávání dat do pole editoru](../../../cs/images/fields/adding-custom-fields-editor-field/02-fields-editor-data-entry.png)

## Zobrazení dat

Následující snímek obrazovky webu ukazuje pole zobrazené v článku. Za umístění
pole odpovídá možnost *Automatické zobrazení* a za vzhled pole odpovídá vaše
šablona.

V zobrazení článku se zadaný text zobrazuje pod nadpisem, ale je součástí
odrážkového seznamu pro danou položku pole.

Vyhledejte položku **Poznámky k pěstování**.

![Zobrazení pole editoru na webu](../../../cs/images/fields/adding-custom-fields-editor-field/03-fields-editor-site.png)

*Přeložil openai.com*