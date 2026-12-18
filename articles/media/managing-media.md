<!--
{
    "source": "https://docs.joomla.org/J4.x:Managing_Media",
    "title": "Spr\u00e1va m\u00e9di\u00ed",
    "description": " ",
    "author": ""
}
-->

## Úvod

V Joomla jsou média obrázky a soubory, které se zobrazují jako ilustrace
nebo odkazy v článcích, modulech, šablonách a podobně. Důležitou vlastností
médií je, že jsou poskytována přímo webovým serverem bez zpracování kódem
Joomly. To je rychlé a efektivní. Mějte také na paměti, že média jsou
obvykle uložena ve složce **images** vašeho webu Joomla. Nezaměňujte ji se
složkou **media**, která obsahuje soubory JavaScriptu a stylů.

Obrázková a souborová média se spravují pomocí komponenty Média v Joomle.
Umožňuje uspořádat obsah médií do stromu složek, nahrávat jednotlivé položky,
provádět některé základní úpravy obrázků a vkládat obrázky a odkazy přímo do
článků.

## Jak získat přístup

Z rozhraní administrace Joomla existuje několik způsobů, jak otevřít
komponentu Média:

- V nabídce administrace vyberte **Obsah → Média**.
- Na hlavním panelu vyberte **Panel webu → Média**.
- Na obrazovce úprav článku vyberte **Obsah CMS → Média**.

V prvních dvou případech se komponenta Média zobrazí na běžné obrazovce
komponenty. V posledním případě se zobrazí v modálním dialogovém okně.

## Snímek obrazovky

Následující obrázek znázorňuje stránku Média krátce po instalaci Joomly,
kdy je vybrána složka cassiopeia/sampledata. Pro ukládání souborů, které
nejsou obrázky, byla přidána složka *files* a pro znázornění odstranění složky
byla přidána další složka s názvem *garbage*:

![Stránka Média zobrazující ukázková data cassiopeia](../../../cs/images/media/managing-media/01-media-sample-data-cassiopeia.png)

## Správa složek

Názvy podsložek ve stromu složky images se stávají součástí adresy URL
obrázku, proto je z důvodu odkazování a optimalizace pro vyhledávače
důležité, aby názvy odpovídaly určitým pravidlům:

- pouze malá písmena
- bez mezer a interpunkce
- v případě potřeby použijte pomlčku k vytvoření snadno čitelných slov,
  například deciduous-trees místo deciduous_trees.

Než začnete pro svůj web vytvářet větší množství obsahu, může být užitečné
předem promyslet, jak byste mohli obsah kategorizovat, a případně vytvořit
strom složek images podobný stromu kategorií. Jinak můžete skončit s velmi
velkým množstvím obrázků a souborů v kořenové složce stromu images, což bude
obtížné spravovat. Pokud se později rozhodnete přesunout obrázky do lepší
struktury, budete muset ve svých článcích najít odkazy na tyto obrázky a
změnit je. To může být časově náročný a skličující úkol!

### Navigace ve složkách

Pomocí stromu složek ve sloupci **Místní** vyberte složku. V uvedeném
příkladu byla nejprve vybrána složka cassiopeia. Tím se zobrazila složka
*sampledata*, která byla následně vybrána pro zobrazení jejího obsahu.

Aktuální umístění je také uvedeno v navigační cestě nad obrázky. V tomto
případě **images → cassiopeia → sampledata**.

Pokud vyberete jinou složku, předchozí složka na stejné úrovni se zavře.

### Vytvoření složky

- Vyberte nadřazenou složku, ve které má být nová složka vytvořena.
- Vyberte tlačítko **Vytvořit novou složku**.
- Ve vyskakovacím okně *Vytvořit novou složku* zadejte název složky do pole
  **Název složky**.
- Klikněte na tlačítko **Vytvořit**.
- Nová složka se zobrazí ve vybrané nadřazené složce spolu
  se zelenou systémovou zprávou o úspěšném provedení.

### Odstranění složky

**Upozornění: odstraněním složky odstraníte také veškerý její obsah!**

- Pomocí stromu adresářů zobrazeného v části **Místní** vyberte nadřazenou
  složku složky, která má být odstraněna. Zobrazí se všechny složky a soubory
  v nadřazené složce.
- Přesuňte kurzor na složku, která má být odstraněna, v oblasti médií.
  Zešedne a vlevo nahoře se zobrazí tlačítko.
- Vyberte tlačítko. Zobrazí se zaškrtnutí označující, že je složka vybrána.
- Na panelu nástrojů vyberte tlačítko **Odstranit**.
- Ve vyskakovacím dialogovém okně **Potvrdit odstranění** vyberte tlačítko
  **Odstranit**. Složka bude odstraněna spolu se všemi svými soubory,
  podsložkami a jejich soubory.

Složka vybraná k odstranění je znázorněna níže:

![Stránka Média zobrazující složku garbage](../../../cs/images/media/managing-media/02-media-sample-data-garbage-select.png)

## Panel nástrojů oblasti médií

Jedná se o lištu nad seznamem obrázků, souborů a složek, která obsahuje
tlačítka pro různé úkoly.

### Zaškrtávací políčko

Zaškrtávací políčko, které umožňuje vybrat všechny položky ve složce
zobrazené v oblasti médií. Můžete je použít k odstranění všech aktuálních
položek bez odstranění složky.

### Navigační cesta

Pomocí názvů složek nad oblastí médií se můžete ve struktuře složek vracet
zpět.

Dvojitým kliknutím na název složky v oblasti médií tuto složku otevřete.

### Hledání

Pokud máte dlouhý seznam obrázků a souborů, můžete vyhledávat položky
obsahující libovolnou skupinu znaků. Vyhledávání probíhá průběžně: jakmile
do hledaného výrazu přidáte další znaky, seznam se zúží pouze na položky,
které tento řetězec znaků obsahují.

### Zvětšení

Pomocí tlačítek zvětšení můžete zvětšit nebo zmenšit velikost miniatur.
V závislosti na velikosti obrazovky můžete vedle sebe vidět 2, 4, 6 nebo 8
obrázků miniatur.

### Zobrazení seznamu nebo miniatur

V zobrazení miniatur vyberte symbol seznamu a přepněte do zobrazení seznamu. V
zobrazení seznamu vyberte symbol miniatur a přepněte do zobrazení miniatur. V
zobrazení seznamu uvidíte mimo jiné informace o velikosti a rozměrech obrázku.

### Ikona informací

Výběrem ikony informací otevřete boční panel s informacemi o vybrané položce.

*Přeloženo webem openai.com*