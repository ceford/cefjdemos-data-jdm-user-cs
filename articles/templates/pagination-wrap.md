<!--
{
    "source": "https://jdocmanual.org/jdocmanual?article=user/templates/pagination-wrap",
    "title": "Obt\u00e9k\u00e1n\u00ed str\u00e1nkov\u00e1n\u00ed",
    "description": "Nau\u010dte se jednoduchou metodu, jak zajistit obt\u00e9k\u00e1n\u00ed seznamu str\u00e1nkov\u00e1n\u00ed na \u00fazk\u00fdch obrazovk\u00e1ch. ",
    "author": ""
}
-->

V Joomla mohou být seznamy článků, uživatelů a dalších položek velmi dlouhé, proto se zobrazují po dávkách, ve výchozím nastavení po 20 položkách. 

## Běžný pruh stránkování

Pro procházení dávek je pod seznamem položek pruh stránkování, který uživateli umožňuje vybrat další dávku položek, jak je znázorněno na tomto obrázku:

![běžný pruh stránkování seznamu](../../../en/images/templates/pagination-wrap/01-pagination-wide-screen.png)

## Stránkování na úzkých obrazovkách

Pruh stránkování funguje dobře na širokých obrazovkách. Na úzkých obrazovkách však může být pruh stránkování širší než obrazovka. To způsobí nutnost posouvat stránku doprava, aby bylo možné najít další prvky na stránce, například nabídky typu hamburger.

![pruh stránkování na úzké obrazovce](../../../en/images/templates/pagination-wrap/02-pagination-narrow-screen.png)

Na obrázku výše jsou všechny prvky v šedé oblasti vpravo zpočátku *mimo obrazovku* a pravděpodobně budou přehlédnuty. Uživatel musí stránku posunout doprava, aby je viděl. V tomto případě jsou prvky mimo obrazovku ikona nástrojové lišty vpravo nahoře a ikona nabídky vpravo dole.

## Oprava pomocí přepsání šablony

Tato oprava přidá třídu *flex-wrap* do kódu, který generuje pruh stránkování.

- V administraci přejděte na Systém > Šablony administrace > Atum – Podrobnosti a soubory
- Volitelně vyberte html > layouts, abyste se podívali, co se zde nachází
- Vyberte kartu **Vytvořit přepsání**
- V poli Rozvržení vyberte **joomla** a poté **pagination**
- Na kartě Editor vyberte html > layouts > joomla > pagination > **links.php**
- Najděte řádek 70 obsahující `<ul class="pagination ms-auto me-0">`
- Přidejte `flex-wrap` do seznamu tříd: `<ul class="pagination ms-auto me-0 flex-wrap">`
- **Uložit a zavřít**
- Volitelné: Můžete odstranit soubory /html/layouts/joomla/pagination/link.php a /html/layouts/joomla/pagination/links.php

Podívejte se na výsledek na širokých i úzkých obrazovkách. Úzká obrazovka nyní zobrazuje ikonu nástrojové lišty a ikonu nabídky v běžné šířce obrazovky:

![upravený pruh stránkování na úzké obrazovce](../../../en/images/templates/pagination-wrap/02-modified-pagination-narrow-screen.png)

U šablony webu postupujte podle těchto pokynů, ale vytvořte přepsání v šabloně Cassiopeia.

*Přeložil openai.com*