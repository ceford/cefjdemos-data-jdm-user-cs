<!--
{
    "source": "https://docs.joomla.org/J4.x:Adding_a_New_Menu",
    "title": "P\u0159id\u00e1n\u00ed nov\u00e9 nab\u00eddky",
    "description": " ",
    "author": ""
}
-->

## Úvod

Aby byl obsah na vašem webu Joomla! přístupný, musí být přiřazen k nabídce. Standardní instalace Joomla! za vás vytvoří **Hlavní nabídku**. V mnoha případech budete používat pouze jednu nabídku, ale můžete jich mít více. To vám umožní vytvářet nabídky pro různé typy obsahu, skrytý obsah, obsah specifický pro uživatelské role a další.

Vytvoření použitelné nabídky se skládá ze tří kroků:

1. Vytvořte nabídku. Jedná se o kontejner pro položky nabídky.
2. Vytvořte modul nabídky. Ten umožňuje umístit nabídku na stránku.
3. Vytvořte položky nabídky. Jedná se o položky, které může uživatel vybrat a které vedou na konkrétní stránky.

Tento snímek obrazovky zobrazuje nabídky dostupné na vícejazyčném webu. V počáteční instalaci Joomla! existuje jediná *Hlavní nabídka*.

![Seznam nabídek](../../../cs/images/menus/adding-a-new-menu/01-menus-manage.png)

Seznam umožňuje vybrat libovolné zelené nebo červené tlačítko a přejít přímo na seznam položek nabídky v dané nabídce a stavu.

Tento návod popisuje kroky potřebné k vytvoření nabídky na webu Joomla!.

## Vytvoření nové nabídky

Novou nabídku vytvoříte jedním z následujících postupů:

- V nabídce administrátora vyberte *ikonu panelu nabídek*, čímž přejdete na panel nabídek, a poté vyberte **Spravovat**. Nebo...
- V nabídce administrátora rozbalte sekci *Nabídky* a poté vyberte **Spravovat**.
- Na panelu nástrojů vyberte tlačítko **+ Nová**.
- Ve formuláři pro zadání údajů nabídky vyplňte následující pole:
  - **Název**: Vhodný název nabídky. Používá se k identifikaci nabídky ve Správci nabídek.
  - **Jedinečný název**: Měl by to být jedinečný identifikační název, který Joomla! používá k identifikaci této nabídky. Mezery nejsou povoleny, můžete však použít znak „-“ například jako resources-menu.
  - **Popis**: Ačkoli není vyžadován, na webu s mnoha nabídkami je často užitečný. V seznamu nabídek se zobrazuje pod *Názvem*, jak je znázorněno výše.
![Nová nabídka](../../../cs/images/menus/adding-a-new-menu/02-menus-new.png)

- **Uložit a zavřít**

V seznamu nabídek má nově vytvořená nabídka tlačítko označené **Přidat modul pro tuto nabídku**, což je další fáze vytváření nabídky. Mohli byste začít přidávat položky nabídky a k vytvoření modulu nabídky se vrátit později.

## Vytvoření modulu pro nabídku

Ve sloupci *Propojené moduly* v seznamu nabídek lze vybrat libovolný existující modul nabídky za účelem jeho úprav. Můžete si jej prohlédnout a poté jej *Zavřít* bez provedení změn. U nové nabídky vyberte tlačítko **Přidat modul pro tuto nabídku**, čímž otevřete modální okno obsahující formulář pro zadání údajů modulu nabídky.

![Formulář pro zadání údajů modulu nabídky](../../../cs/images/menus/adding-a-new-menu/03-menus-module.png)

Pole k vyplnění:

* Pole **Název** je povinné, proto vytvořte popisný název.
* Tlačítko **Zobrazit název** vpravo slouží k *zobrazení* nebo *skrytí* názvu modulu, což je běžná funkce všech modulů.
* Pole **Vybrat nabídku** by mělo zobrazovat název nabídky, kterou jste právě vytvořili.
* Pole **Pozice** slouží k výběru pozice v šabloně, na které chcete nabídku zobrazit.
* Po zadání základních údajů vyberte **Uložit a zavřít**.

Ve formuláři *Upravit nastavení modulu* je k dispozici mnoho možností. Jsou popsány na obrazovce nápovědy dostupné ve formuláři *Modul: Upravit*. Jedná se o stejný formulář, ale zobrazený na běžné stránce namísto v modálním okně. Přístup k němu získáte prostřednictvím nabídky administrátora, přes cestu Obsah / Moduly webu na seznam Modulů webu.

Poznámka: vzhled nabídky podle vašich představ závisí na nastylování šablony.

## Přidání položek do nabídky

Chcete-li vytvořit odkazy v nabídce, musíte přidat **Položky nabídky**. V Joomle existuje mnoho
*Typů položek nabídky* a komponenty třetích stran mohou přidat další typy. V tomto návodu bude přidán
odkaz na jeden článek.

Článek můžete vytvořit předem nebo jej můžete vytvořit během procesu vytváření
nabídky. V každém případě musí článek existovat dříve, než pro něj lze vytvořit položku nabídky. V tomto příkladu se článek bude také jmenovat
*Zdroje*. Je určen k tomu, aby obsahoval seznam odkazů na soubory PDF.

V seznamu **Nabídky** vyberte ve sloupci **Položky nabídky** ikonu
nově vytvořené nabídky, v tomto příkladu *Zdroje*. Zpočátku nejsou k dispozici žádné položky nabídky, takže seznam pouze zobrazuje *Nebyly nalezeny žádné odpovídající výsledky*.

- Výběrem tlačítka **Nová** na panelu nástrojů vytvořte novou položku nabídky.
- Do pole **Název** zadejte název, který chcete zobrazit v nabídce.
- V poli **Typ položky nabídky** vyberte tlačítko **Vybrat**, čímž otevřete modální dialogové okno obsahující seznam komponent. Každá z nich má rozevírací seznam odhalující
seznam dostupných typů položek nabídky.
  - Vyberte **Články** a poté **Jeden článek**.
- V poli **Vybrat článek**: **Buď:**
  - Pomocí tlačítka **Vybrat** vyberte existující článek. Otevře se
  seznam článků, ze kterého můžete vybírat. **Nebo:**
  - Pomocí tlačítka **Vytvořit** vytvořte nový článek. Stačí zadat
  název článku. Podrobný obsah bude pravděpodobně nejlepší doplnit později.
- Zkontrolujte, zda je pole **Nabídka** nastaveno na novou nabídku.
- Pole **Stav** by mělo být nastaveno na **Publikováno**.
- Vyberte **Uložit a zavřít**.

![Formulář pro zadání údajů položky nabídky](../../../cs/images/menus/adding-a-new-menu/04-menus-single-article.png)

Podle potřeby přidejte do nové nabídky další položky nabídky.

Po přidání položek do nabídky zkontrolujte, zda se nabídka na webu zobrazuje
na správném místě.

![Zobrazení nabídky](../../../cs/images/menus/adding-a-new-menu/05-menus-display.png)

*Přeložil openai.com*