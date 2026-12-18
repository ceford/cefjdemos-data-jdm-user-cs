<!--
{
    "source": "https://docs.joomla.org/J4.x:Article_Headings",
    "title": "\u010cl\u00e1nek: \u00dapravy \u2013 nadpisy",
    "description": " ",
    "author": ""
}
-->

## Sémantika nadpisů

Nadpisy definují sémantickou strukturu stránky. Lze je použít k
vytvoření automatického obsahu a jako navigační pomůcky pro uživatele
se zdravotním postižením. Úrovně nadpisů sahají od h1 do h6. Jedna stránka
by měla obsahovat pouze jeden nadpis h1, kterým je obvykle název stránky. Nadpis h1
by neměl být v článku používán. V článku by měly být nadpisy vnořeny tak,
aby vytvořily strukturu, ve které každá úroveň nadpisu uvádí jasně definovanou
část. Příklad, kde je název stránky h1 „Zvířata“:

```
    ... text on animals in general ...
    <h2>Amphibians</h2>
    ... text on amphibians in general ...
    <h3>Frogs</h3>
    ... text on frogs ...
    <h3>Newts</h3>
    ... text on newts ...
    <h2>Reptiles</h2>
    ... text on reptiles in general ...
    <h3>Crocodiles</h3>
    ... text on crocodiles ...
    <h3>Turtles<h3>
    ... text on turtles ...
```

Nadpisy usnadňují čtení. Dlouhé bloky textu na webových stránkách
odrazují! Nechte je pro romány.

Nadpisy by měly být krátké, čím kratší, tím lepší. Stačí jedno slovo.
Celé věty nejsou vhodnými nadpisy! Nadpisy by neměly končit
tečkou.

Sémantické nadpisy by neměly vynechávat úrovně, například zahrnutím h4 do bloku
h2 pouze za účelem dosažení určitého vzhledu.

## Vložení nadpisu článku

Otevřete článek, který chcete upravit. Všimněte si, že výchozí textový kontejner je 
odstavec označený písmenem `P` v informačním pruhu pod textovou oblastí
v dolní části okna úprav. Výchozí kontejner lze změnit v možnostech
editoru, což je však popsáno jinde. Když napíšete nový řádek následovaný
nějakým textem, je tento text obsažen v odstavci. Vytvoření nadpisu:

- Umístěte kurzor na začátek existujícího odstavce nebo na
  konec textu, pokud vytváříte novou část.
- Napište nadpis a stiskněte nový řádek.
- Vyberte řádek, ze kterého má vzniknout nadpis.
- V tlačítkách formátování editoru, kde je vybrána možnost *Odstavec*:
  - Vyberte **Nadpisy → Nadpis X**, kde X je odpovídající hodnota
    ve vaší hierarchii.
- Vybraný odstavec se změní na nadpis a zobrazí se tučně.
- V dolní části obrazovky indikátor kontejneru zobrazí HX.
- Dvojitým kliknutím na libovolný vybraný text můžete rychle provést změnu, například 
  z P na H2 (přepnutí) nebo z H2 na H3 pomocí vyskakovacího pruhu, jak je znázorněno na následujícím snímku obrazovky:

![formulář úprav článku s vybraným h3](../../../cs/images/articles/article-headings/01-articles-edit-headings.png)

Poznámka: podle konvence používají všechny značky HTML malá písmena. Pokud vyberete
tlačítko *Přepnout editor* a podíváte se na zdrojový kód, uvidíte odstavce a
nadpisy nastavené ve značkách s malými písmeny.

## Tipy

- Dvojitým kliknutím na libovolný výběr textu zobrazíte vyskakovací okno se seznamem možností
  formátování. Volby *Nadpis* a *Citace* se použijí na celý 
  odstavec. Volby *Tučné*, *Kurzíva* a *Podtržení* se použijí na vybrané
  znaky.

*Přeloženo webem openai.com*

