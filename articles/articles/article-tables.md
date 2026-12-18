<!--
{
    "source": "https://docs.joomla.org/J4.x:Article_Tables",
    "title": "\u010cl\u00e1nek: \u00dapravy \u2013 tabulky",
    "description": " ",
    "author": ""
}
-->

## O tabulkách

V HTML se tabulky skládají z řádků a sloupců buněk. Jednoduchá tabulka
může například obsahovat 4 řádky a 4 sloupce, tedy celkem 16 buněk.
Buňky však lze kombinovat vodorovně nebo svisle a vytvářet tak poměrně
složité struktury tabulek. Tabulky mají také méně zjevné prvky, jako je
záhlaví, tělo, zápatí a popisky. Tabulky mohou být vnořené!

Ve výchozím nastavení se buňky tabulky rozšiřují tak, aby se do nich vešel jejich obsah. Jediné stylování vychází ze značek tabulky: buňky záhlaví (`<th>`) mají ve výchozím nastavení
tučný, zarovnaný text, zatímco datové buňky (`<td>`) mají normální text zarovnaný doleva. 

Tabulky by se měly používat pouze pro skutečně tabulární data, například
pro jízdní řád nebo kalendář, kde je důležité zachovat strukturu řádků a
sloupců. Tabulky by se neměly používat pro rozvržení, například
pro umístění obrázků nebo textu vedle sebe.

Další informace najdete v následujících článcích:

- [Základy tabulek](https://developer.mozilla.org/en-US/docs/Learn/HTML/Tables/Basics)
- [Pokročilé funkce a přístupnost](https://developer.mozilla.org/en-US/docs/Learn/HTML/Tables/Advanced)
- [Stylování tabulek](https://developer.mozilla.org/en-US/docs/Learn/CSS/Building_blocks/Styling_tables)

Tabulky představují dilema! Pokud vložíte tabulku pomocí nástrojů tabulek
TinyMCE, bude tabulka v editačním okně i na webu vypadat dobře, ale rozvržení
je vytvořeno pomocí vložených stylů CSS, kterých může být mnoho a jejich úprava
může být obtížná. Pokud tabulku vložíte jako čisté HTML, výsledek nebude
v textovém editoru TinyMCE vypadat dobře, ale můžete využít třídy Bootstrapu
a na webu bude tabulka vypadat mnohem lépe. Níže jsou popsány oba způsoby.

## Vložení tabulky pomocí nástrojů TinyMCE

Začněte vytvořením tabulky:

- Otevřete článek, který chcete upravit.
- Umístěte kurzor na prázdný řádek, na kterém se má tabulka objevit.
- V prvním řádku nástrojů TinyMCE vyberte tlačítko *Tabulka*.
- V rozevírací nabídce vyberte možnost Tabulka a poté pohybem kurzoru určete 
  počet řádků a sloupců. K tomu lze použít také šipky na klávesnici. 
- Vyberte poslední buňku matice 4 × 4.
- Vyplňte buňky tabulky.

Možnosti úprav:

- Nad nebo pod vybranou buňku můžete vložit řádek.
- Před nebo za vybranou buňku můžete vložit sloupec.
- Můžete odstranit řádek nebo sloupec.
- Okraje sloupců můžete přetáhnout a změnit tak šířku nebo výšku sloupců.
- Buňky můžete sloučit – přetažením přes buňky je vyberte a poté
  použijte Tabulka -> Buňka - > Sloučit buňky.
- Můžete vybrat Vlastnosti tabulky včetně šířky, stylu a barvy okraje a
  barvy pozadí.

Pokud použijete tlačítko Přepnout editor, uvidíte, že rozvržení je vytvořeno
pomocí vložených stylů v každém řádku a každé buňce. Zde je krátká ukázka"

```html
<table style="border-collapse: collapse; width: 100%; height: 96px;" border="1"><colgroup><col style="width: 24.9735%;"><col style="width: 24.9735%;"><col style="width: 24.9735%;"><col style="width: 24.9735%;"></colgroup>
<tbody>
<tr style="height: 24px;">
<td style="height: 24px;">Day</td>
<td style="height: 24px;">Morning</td>
<td style="height: 24px;">Afternoon</td>
<td style="height: 24px;">Evening</td>
</tr>
<tr style="height: 24px;">
<td style="height: 24px;">Tuesday</td>
<td style="height: 24px;">Welcome</td>
<td style="height: 24px;">Presentations</td>
<td style="height: 24px;">BBQ</td>
</tr>
...
</tbody>
</table>
```

## Vložení tabulky jako HTML

Pokud dáváte přednost, můžete vynechat vložené styly a použít třídy Bootstrapu.
Budete muset upravit tabulku vytvořenou nástroji tabulek TinyMCE nebo ji
napsat sami. Vypadala by takto:

```html
<div class="table-responsive">
<table class="table table-striped table-bordered table-group-divider">
<thead>
<tr>
<th>Day</th>
<th>Morning</th>
<th>Afternoon</th>
<th>Evening</th>
</tr>
</thead>
<tbody class="table-group-divider">
<tr>
<th>Tuesday</th>
<td>Welcome</td>
<td>Presentations</td>
<td>BBQ</td>
</tr>
...
</tbody>
</table>
</div>
```

Třídy Bootstrapu zde mají následující účinky:

- `table` – použije několik stylů pro vytvoření pěkného standardního rozvržení tabulky.
- `table-striped` – střídající se řádky jsou tmavé a světlé.
- `table-bordered` – použije okraje buněk.
- `table-group-divider` – použije tučnou čáru nad prvkem.
- `table-responsive` – umožní vodorovné posouvání široké tabulky.

Následující snímek obrazovky webu ukazuje tabulku programu konference s
výchozími vloženými styly TinyMCE a podobnou tabulku se styly Bootstrapu:

![Příklady tabulek](../../../cs/images/articles/article-tables/01-articles-site-tables.png)

Další možnosti najdete v dokumentaci Bootstrapu v části [Tabulky](https://getbootstrap.com/docs/5.3/content/tables/).

## Dodatek

HTML tabulky můžete umístit do vlastního modulu a tento modul
zahrnout do článku. V článku se zobrazí jako `{loadmoduleid xx}`, kde xx je ID modulu. 

*Přeložil openai.com*

