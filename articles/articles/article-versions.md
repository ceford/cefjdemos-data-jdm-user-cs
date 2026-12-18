<!--
{
    "source": "https://docs.joomla.org/Help4.x:Components_Version_History",
    "title": "\u010cl\u00e1nek: Verze",
    "description": " ",
    "author": ""
}
-->

## Úvod

Ve formuláři pro úpravu článku Joomla se při každém uložení článku
automaticky vytvoří nová verze. Počet verzí, které se mají uchovávat pro každý článek,
lze nastavit na stránce *Články: Možnosti* na kartě *Rozvržení úprav*. Výchozí hodnota je 10.
Upozorňujeme, že se nejedná o kartu *Možnosti* na stránce *Články: Upravit*. Aktuální
verze je obvykle poslední uloženou verzí.

Jedna nebo více verzí může být označena jako *Uchovat navždy*. Takové verze nebudou
automaticky odstraněny, ani pokud dojde k překročení maximálního počtu verzí.

Vyskakovací dialog *Verze* slouží ke správě předchozích verzí
upravované položky. Podobná historie verzí je k dispozici pro články,
bannery a klienty, kontakty, zpravodajské kanály, uživatelské poznámky a všechny kategorie.

Poznámka: Vlastní pole se v různých verzích neukládají.

## Jak získat přístup

Při úpravě položky vyberte na panelu nástrojů tlačítko **Verze**.

## Snímek obrazovky

![Vyskakovací dialog verzí](../../../cs/images/articles/article-versions/01-articles-versions.png)

## Záhlaví sloupců

- **Zaškrtávací políčko** Toto zaškrtávací políčko slouží k výběru nebo zrušení výběru všech viditelných verzí
  v seznamu. Pokud je vybráno kterékoli zaškrtávací políčko, aktivují se tlačítka panelu nástrojů
  a lze je použít k provedení akce s vybranými položkami.
- **Datum** Čas a datum uložení verze. Kliknutím na
  tento odkaz se v místním okně otevře náhled této verze. Upozorňujeme,
  že za jedním z dat bude následovat symbol hvězdičky. Ten
  označuje verzi, která je aktuálně uložena a upravována.
- **Poznámka k verzi** Při úpravě položky máte možnost zadat
  poznámku k verzi. Ta vám může pomoci zapamatovat si, které informace
  která verze obsahuje. Pokud jste před uložením položky zadali poznámku k verzi,
  zobrazí se v tomto sloupci.
- **Uchovat navždy** Tento sloupec zobrazuje, zda jste
  verzi označili jako Uchovat navždy. Za normálních okolností bude každá verze
  uchována podle nastavení na stránce možností komponenty. Výchozí
  nastavení umožňuje uchovat maximálně 10 předchozích verzí položky. V takovém
  případě se při uložení položky, která již má 10 uložených verzí,
  nejstarší verze odstraní. Pokud je verze označena jako Uchovat navždy,
  nebude započítána mezi uložené verze a nebude odstraněna po dosažení maximálního počtu. Chcete-li funkci Uchovat navždy
  zapnout nebo vypnout, zaškrtněte políčko u verze a poté na panelu nástrojů vyberte tlačítko *Zapnout/vypnout uchování*.
- **Autor** Uživatel, který tuto verzi uložil.
- **Počet znaků** Celkový počet znaků uložených v této verzi.
  Zahrnuje názvy sloupců databáze i znaky položky.

## Panel nástrojů

V horní části stránky uvidíte panel nástrojů zobrazený na
snímku obrazovky výše. K dispozici jsou tyto funkce:

- **Obnovit** Aktuální verze položky je označena hvězdičkou
  napravo od data. Pokud chcete obnovit některou z ostatních uložených
  verzí, zaškrtněte políčko u požadované verze a vyberte tlačítko
  *Obnovit*. Aktuální verze položky bude nahrazena vybranou verzí
  a obrazovka úprav se znovu načte s obnovenou verzí otevřenou v editoru.
- **Náhled** Chcete-li zobrazit náhled verze, vyberte buď položku ve sloupci Datum,
  nebo zaškrtněte políčko a klikněte na tlačítko Náhled. V samostatném okně
  prohlížeče se zobrazí vybraná verze položky, podobně jako na
  snímku obrazovky níže. Po prohlédnutí verze okno prohlížeče zavřete.
![Dialog náhledu verzí](../../../cs/images/articles/article-versions/02-articles-versions-preview.png)

- **Porovnat** Chcete-li porovnat dvě verze a zjistit, co se změnilo, klikněte
  na zaškrtávací políčka u jednotlivých verzí a klikněte na tlačítko Porovnat.
  Otevře se nové okno prohlížeče, jak je znázorněno na snímku obrazovky
  níže. První sloupec obsahuje název pole, druhý starší verzi,
  třetí novější verzi a poslední sloupec zvýrazňuje rozdíly
  mezi oběma verzemi.
![Dialog porovnání verzí](../../../cs/images/articles/article-versions/03-articles-versions-compare.png)

- **Zapnout/vypnout uchování** Toto tlačítko umožňuje zapnout nebo vypnout
  funkci Uchovat navždy pro určitou verzi. Za normálních okolností se nejstarší verze položky
  automaticky odstraní, jakmile je překročen maximální počet verzí (nastavený
  v možnostech komponenty). Pokud u verze nastavíte vlastnost Uchovat navždy,
  nikdy nebude automaticky odstraněna.
- **Odstranit** Toto tlačítko umožňuje ručně odstranit jednu nebo více
  verzí. Zaškrtněte políčko u verzí, které chcete odstranit, a
  poté vyberte tlačítko Odstranit. Upozorňujeme, že tímto krokem se *neodstraní*
  upravovaná položka. Odstraní se pouze vybraná verze položky.

*Přeložil openai.com*