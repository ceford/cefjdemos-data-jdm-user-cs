<!--
{
    "source": "https://docs.joomla.org/J4.x:Create_and_Manage_Article_Categories",
    "title": "\u010cl\u00e1nky: Kategorie",
    "description": " ",
    "author": ""
}
-->

## Úvod

Představte si knihovnu bez klasifikačního systému: knihy jsou jednoduše umístěny
na police v pořadí, v jakém byly přijaty. To není příliš
užitečné, pokud má knihovna miliony knih a hledáte
něco o historii, zahradničení nebo vědě. Stejný argument
platí i pro články. Pokud máte desítky, stovky nebo tisíce
článků, opravdu potřebujete způsob, jak je klasifikovat, abyste
snadno našli to, co potřebujete. K tomu slouží kategorie.

Kategorie Joomla! může obsahovat články i podkategorie v
stromové struktuře zanořené do libovolné hloubky, ačkoli je nepravděpodobné,
že budete chtít jít dále než do hloubky tří nebo čtyř úrovní. Pokud jsou
například vaše články o přírodě, můžete je klasifikovat takto:

- Zvířata
  - Ptáci
    - Jestřábi
    - Pěnkavy
    - Rackové
  - Savci
    - Lidoopi
    - Opice
    - Hlodavci
- Rostliny
  - Květy
    - Sedmikrásky
    - Růže
  - Stromy
    - Duby
    - Jilmy

V tomto příkladu může kategorie *Zvířata* obsahovat články o
zvířatech obecně i podkategorie pro články o různých
typech zvířat.

Joomla poskytuje jedinou výchozí kategorii s názvem Nezařazené. Každý
článek, který není přiřazen ke konkrétní kategorii, kterou jste vytvořili,
se stane členem kategorie Nezařazené. Kategorie vytváříte podle
potřeby tak, aby odpovídaly charakteru vašich článků.

Článek může být pouze v jedné kategorii. Za určitých okolností to
není úplně dostačující. Představte si například, že chcete hledat knihy
všech druhů napsané v určitém jazyce, všechny rostliny, které jsou jedovaté,
nebo všechna zvířata, která jsou nebezpečná. Právě zde jsou užitečné
štítky. Jsou popsány na jiném místě.

### Používání kategorií

Na stránce správce *Články* obsahuje formulář *Možnosti filtrování*
rozevírací seznam **- Vybrat kategorii -**, který zobrazuje strom kategorií
a umožňuje filtrovat články ve vybrané kategorii. Můžete také vytvořit typy položek nabídky
*Blog kategorie* a *Seznam kategorie* a zobrazovat
návštěvníkům webu články z vybrané kategorie.

## Přidávání kategorií a podkategorií

Na stránku *Články: Nová kategorie* vedou různé cesty:

- Přes **Úvodní nástěnku** Vyberte **symbol plus (+)** vpravo od
  odkazu *Kategorie článků*. Ten vede na stránku se seznamem
  *Články: Kategorie*.
- Přes **nabídku správce** Vyberte položku *Obsah*, čímž rozbalíte seznam,
  a poté vyberte **symbol plus (+)** vpravo od odkazu *Kategorie*.
- Přes **nástěnku obsahu** Vyberte ikonu nástěnky vpravo od odkazu
  *Obsah* v nabídce správce a poté na nástěnce v panelu *Obsah*
  vyberte **symbol plus (+)** vpravo od odkazu *Kategorie*.
- Přes **Články: Kategorie** Použijte libovolnou cestu na stránku se seznamem a
  na panelu nástrojů vyberte tlačítko **Nová**.

Následující snímek obrazovky zobrazuje na úvodní nástěnce odkaz *Kategorie článků*
na seznam kategorií a přilehlý *symbol plus*, který vede na formulář
*Články: Nová kategorie*.

![Ikona pro přidání kategorie zvýrazněná na úvodní nástěnce](../../../cs/images/articles/articles-categories/01-category-add-via-home-dashboard.png)

## Formulář Články: Nová kategorie

![Editační formulář nové kategorie článků](../../../cs/images/articles/articles-categories/02-article-category-edit.png)

Výše uvedený snímek obrazovky zobrazuje vyplněný formulář. Obsah je třeba zadat
pouze do dvou polí. Všechna ostatní mají výchozí nebo prázdné hodnoty, které můžete
zatím ponechat a vyplnit později, až to bude potřeba.

- **Název** Toto je jediné povinné pole. Měl by být krátký, ale
  výstižný.

### Karta Kategorie

- **Popis** Ačkoli toto pole není povinné, může se zobrazovat na stránkách se seznamem kategorií
  webu řízených položkami nabídky. Možná se budete muset k popisu později vrátit
  a aktualizovat jej.
- **Nadřazená kategorie** Pokud je nastavena možnost *- Bez nadřazené kategorie -*, je tato nová položka potenciální nadřazenou
  kategorií pro ostatní kategorie. Pokud je jako nadřazená vybrána jiná kategorie,
  je tato nová položka podkategorií.
- **Stav** Ve výchozím nastavení je nová kategorie nastavena jako *Publikovaná*. Stav
  kategorie můžete změnit na *Publikovaná*, *Nepublikovaná*, *Archivovaná* nebo *V koši*.
  [ToDo] Vysvětlete, co se stane, když je kategorie nepublikovaná...
- **Přístup** Ve výchozím nastavení je přístup nastaven na *Veřejný*. Mezi další možnosti
  omezení přístupu patří *Hosté*, *Registrovaní*, *Speciální* a *Superuživatelé*.
  [ToDo] Vysvětlete, jak lze přístup ke kategorii použít...
- **Jazyk** U vícejazyčných webů nastaví hodnota *Vše* novou kategorii jako
  nezávislou na jazyku webu. Pokud je nastavena konkrétního jazyka,
  bude dostupná pouze na stránkách používajících daný jazyk.
- **Štítky** Pokud je používáte, můžete ke kategorii přidat jeden nebo více štítků.
  Nastavení štítků na úrovni kategorie je dobrý způsob, jak zachovat konzistenci. Pro tento
  návod byl vytvořen štítek *Příroda* a použit k filtrování seznamů tak, aby zobrazovaly pouze
  položky související s návody.
- **Poznámka** a **Poznámka k verzi** Pomocí těchto polí můžete podle potřeby přidat relevantní poznámky.

### Karta Možnosti

Nastavení na této kartě ovlivňuje vzhled této kategorie na stránkách webu.

- **Rozvržení** Týká se umístění obsahu na stránce. V závislosti na použité komponentě a šabloně může být k dispozici několik rozvržení.
  [Úkol] Příklady...
- **Obrázek** Možná budete chtít použít obrázek jako ikonu, aby bylo možné tuto kategorii okamžitě rozpoznat v seznamu kategorií. Pokud je použit k tomuto účelu, není potřeba *Popis obrázku (alternativní text)*, ale mělo by být zaškrtnuto políčko *Bez popisu*.

### Uložit a zavřít

- **Uložit a zavřít** Dokončení úprav této kategorie. Nebo v rozevíracím seznamu...
  - **Uložit a nový** Uloží tuto kategorii a otevře nový editační formulář pro novou kategorii. Můžete například začít vytvářet strom kategorií přidáním kategorie *Lidoopi* s nadřazenou kategorií *Savci*.
  - **Uložit do nabídky jako seznam** ...
  - **Uložit do nabídky jako blog** ...
  - **Uložit jako kopii** ...

Zavření editačního formuláře vede na stránku se seznamem **Články: Kategorie**.

![Seznam kategorií filtrovaný podle štítku Příroda](../../../cs/images/articles/articles-categories/03-categories-list.png)

### Uložit do nabídky jako seznam

Výběrem této položky z rozevíracího seznamu *Uložit a zavřít* uložíte a zavřete editační formulář kategorie a otevřete nový formulář položky nabídky se všemi údaji potřebnými k vytvoření *seznamu kategorie* pro tuto kategorii. Možná budete chtít změnit *Název*. Mohl by to být například *Seznam článků o savcích*, aby bylo zřejmé, že se pravděpodobně jedná o seznam článků.

Na kartě *Zobrazení stránky* zkuste nastavit pole *Zobrazit nadpis stránky* na hodnotu *Zobrazit*.
Tím se v horní části stránky zobrazí tučným písmem *Seznam článků o savcích*, což jí dodá celkově ucelenější vzhled.

### Uložit do nabídky jako blog

Výběrem této položky z rozevíracího seznamu *Uložit a zavřít* uložíte a zavřete editační formulář kategorie a otevřete nový formulář položky nabídky se všemi údaji potřebnými k vytvoření *blogu kategorie* pro tuto kategorii. Možná budete chtít změnit *Název*. Mohl by to být například *Blog článků o savcích*, aby byly zvýrazněny nejnovější články o savcích.

Na kartě *Zobrazení stránky* zkuste nastavit pole *Zobrazit nadpis stránky* na hodnotu *Zobrazit*.
Tím se v horní části stránky zobrazí tučným písmem *Blog článků o savcích*, což jí dodá celkově ucelenější vzhled.

Následující snímek obrazovky ukazuje zobrazení stránky blogu kategorie na webu během vývoje.

![Stránka blogu kategorie Savci](../../../cs/images/articles/articles-categories/04-category-blog-site-view.png)

## Tipy

- Kategorie článků můžete také vytvářet přímo v článku.
- Nezapomeňte, že článek můžete přiřadit pouze do jedné kategorie.
- Protože nadřazené kategorie i podkategorie mohou mít další
  podkategorie, kategorie pečlivě plánujte a organizujte. Složitá
  hierarchie kategorií může být náročná na správu.
- Další metodou seskupování obsahu v Joomla je použití komponenty
  **Štítky**, která umožňuje přidat k článkům více štítků.
  Použití kategorií a štítků může pomoci minimalizovat počet
  podkategorií a poskytuje efektivní způsob strukturování obsahu
  webu a nabídnutí více možností návštěvníkům při procházení
  obsahu webu.

*Přeložil openai.com*