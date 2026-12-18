<!--
{
    "source": "https://docs.joomla.org/J6.x:Articles:_Filter_Options",
    "title": "\u010cl\u00e1nky: Mo\u017enosti filtrov\u00e1n\u00ed",
    "description": " ",
    "author": ""
}
-->

## Úvod

Po vytvoření prvního článku popsaného v článku Začínáme
v části [Přidání článku](jdocmanual?article=user/getting-started/adding-an-article)
bude seznam článků obsahovat jediný článek. O rok později můžete mít 
tisíc článků a potřebovat použít *Možnosti filtrování*, abyste našli, co potřebujete.

Následující snímek obrazovky zobrazuje články použité k přípravě této sady
výukových programů. Velikost dávky byla nastavena na 5, aby se zkrátila délka
snímku obrazovky.

*Možnosti filtrování* byly otevřeny, aby zobrazily dostupné filtry.

![Seznam článků](../../../cs/images/articles/articles-filter-options/01-articles-filter-options.png)

Tento seznam obsahuje více než 20 článků vytvořených při instalaci
*Vícejazyčných ukázkových dat* a několik dalších článků přidaných později.

## Pořadí řazení

Všimněte si, že výchozí pořadí řazení je *ID sestupně*. Díky tomu je nejnovější
článek na začátku seznamu, což je obvykle to, co potřebujete. 

## Stránkování

Pokud je počet článků větší než *Velikost dávky*, zobrazí se pod seznamem
lišta stránkování. Obsahuje ikony pro přechod na *První stránku,
*Předchozí stránku*, *Další stránku* nebo *Poslední stránku*. Čísla vedou k článkům
na stránce s daným číslem. Lišta stránkování je užitečná, pokud potřebujete
procházet seznam článků.

## Filtry

Všechny filtry fungují *při změně*, ale nastavení filtrů se zapamatuje a
*Možnosti filtrování* zůstanou zobrazené, dokud je vybrán alespoň jeden filtr.

### Vybrat doporučené

- **- Vybrané doporučené -** Vybere doporučené i nedoporučené články.
- **Nedoporučené články** Vybere pouze nedoporučené články.
- **Doporučené články** Vybere pouze doporučené články.

### Vybrat stav

Výchozí výběr článků zahrnuje *Publikované* a *Nepublikované*.
To umožňuje přepínat stav publikování pomocí ikony ve sloupci *Stav*.
Položky ve stavech *V koši* a *Archivováno* jsou zahrnuty pouze při výběru možnosti *Vše*.

- **V koši** Vybere pouze články v koši. Ikona *Stav* zobrazuje ikonu koše,
  kterou lze použít k publikování položky. Tlačítko *Smazat* na
  panelu nástrojů umožňuje úplné smazání kteréhokoli vybraného článku. Zobrazí se
  varovná zpráva. Po smazání použijte tlačítko *Vymazat* pro návrat
  k nefiltrovanému seznamu.
- **Nepublikované** Vybere pouze nepublikované články.
- **Publikované** Vybere pouze publikované články.
- **Archivované** Vybere pouze archivované články. Ikona Stav umožňuje
  změnit stav článku na Nepublikovaný. Archivované články již nejsou
  vyžadovány, ale lze je zpřístupnit pomocí položky nabídky *Archivované
  články*.
- **Vše** Vybere všechny články bez ohledu na stav.

Pokud je třeba změnit stav článku jinak než pomocí ikony ve sloupci
Stav, lze to provést ve formuláři pro úpravu článku.

### Vybrat kategorii

Rozevírací seznam zobrazuje všechny kategorie webu ve stromu podobném tomu,
který se používá na stránce seznamu *Články: Kategorie*. Pokud vyberete jedinou
kategorii, vyberou se všechny články v této kategorii spolu se všemi články
v jejích podkategoriích, pokud není nastaven filtr *Vybrat maximální počet úrovní*. 

Můžete vybrat více kategorií, které nejsou ve stejném stromu kategorií.

### Vybrat přístup

Rozevírací seznam umožňuje výběr článků s určenými *úrovněmi přístupu*.
Řízení přístupu je popsáno v samostatném článku. Stručně řečeno omezuje
viditelnost článků na webu takto:

- **Veřejné** Články dostupné všem.
- **Návštěvník** Články dostupné komukoli, kdo není přihlášen.
- **Registrovaní** Články dostupné komukoli, kdo je přihlášen.
- **Speciální** Články dostupné komukoli, kdo je přihlášen a patří do
  uživatelské skupiny s přiřazeným speciálním přístupem.
- **Superuživatelé** Články omezené pouze na uživatele přihlášené jako superuživatel.

### Vybrat autora

Rozevírací seznam umožňuje výběr článků podle konkrétního autora.

- **Žádný** Jde o zvláštní případ, kdy článek existuje, ale původní
  autor neexistuje. Články mohlo vytvořit více autorů, kteří již
  nemají uživatelské účty.
- **Vytvořeno mnou** Seznam vašich vlastních článků.
- **Jméno autora** Seznam pojmenovaných autorů článků, který může být poměrně dlouhý.
  Použije se skutečné jméno namísto přihlašovacího jména. Podle potřeby vyberte
  autora, abyste zobrazili články tohoto autora.

### Vybrat jazyk

Tento filtr je k dispozici pouze na vícejazyčných webech. Při vytvoření článku
mu lze přiřadit jazyk *Všechny* nebo jeden konkrétní jazyk, jehož název a kód
země jsou uvedeny v poli *Jazyk* formuláře pro zadávání údajů, například
*Angličtina (en-GB)* nebo *Španělština (es-ES)*. Ve filtru jazyků:

- **Všechny** Filtruje články, kterým byl přiřazen jazyk *Všechny*. Neznamená
  to všechny články!
- **Název jazyka (xx-YY)** Seznam nainstalovaných jazyků. Vyberte
  konkrétní jazyk, abyste zobrazili články přiřazené tomuto jazyku.

### Vybrat štítek

Seznam štítků. Vyberte libovolný štítek, abyste zobrazili články, které jej
mají. Lze vybrat více štítků.

### Výběr maximálního počtu úrovní

Tímto se seznam článků omezí na zadaný počet úrovní v hierarchii. Pokud není vybrána žádná hodnota, zahrnou se všechny úrovně. Pokud je nastavena hodnota 1, zahrnou se pouze články na první úrovni stromu kategorií.

## Více filtrů

Na velkých a složitých webech může být nutné použít více filtrů. Filtry se pamatují v rámci relace až do odhlášení nebo do vypršení relace z důvodu neaktivity.

*Přeloženo openai.com*