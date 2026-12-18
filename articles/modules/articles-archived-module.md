<!--
{
    "source": "https://docs.joomla.org/J4.x:How_to_Show_a_Calendar_Month_List_of_Archived_Articles_Using_a_Module",
    "title": "Archivovan\u00e9 \u010dl\u00e1nky",
    "description": " ",
    "author": ""
}
-->

## Úvod

Archivace článků je jedním ze způsobů, jak Joomla! pomáhá spravovat články
webu, protože pomáhá omezit nepřehlednost v administraci. Které archivované
články by ale měli mít návštěvníci webu možnost zobrazit?

Jedním ze způsobů je zobrazit seznam měsíců s archivovanými články pomocí
jednoho z jaderných modulů Joomla!. V tomto příkladu bude **modul Archivované
články** nastaven tak, aby se zobrazoval v postranním panelu webu.

## Vytvoření modulu *Články – Archivované*

Použijte jednu z následujících metod:
* Na domovském ovládacím panelu vyberte položku **Moduly**. Nebo...
* V nabídce administrátora vyberte **Obsah / Moduly webu**.
* V seznamu Modulů (webu) vyberte položku **Archivované články**.

Tím se vytvoří nový modul a otevře se jeho konfigurace.

## Konfigurace modulu

Pro standardní použití modulu je k dispozici jen několik nastavení:

- **Název** Zadejte název modulu.
- **Počet měsíců** Nastavte počet měsíců, které chcete zobrazit. Tyto
se zobrazí jako odkazy ve veřejné části webu. Nastavte pomocí šipek nahoru/dolů
nebo zadejte číslo přímo do pole.
- **Zobrazení/skrytí názvu** Přepnutím na *Zobrazit* nebo *Skrýt* zvolte,
zda se má název zobrazovat.
- **Pozice** Nastavte pozici, na které chcete modul zobrazit ve veřejné
části webu. Pozice jsou určeny šablonou. Tento příklad používá pozici
*Pravý postranní panel* šablony Joomla Cassiopeia.
- **Stav** Ve výchozím nastavení je stav modulu **Publikováno**. Další možnosti
jsou **Nepublikováno** a **V koši**.
- **Začátek publikování** Můžete naplánovat začátek publikování modulu.
- **Konec publikování** Můžete naplánovat, kdy se má publikování modulu
ukončit.
- **Přístup** Pokud chcete určit, kdo může modul zobrazit ve veřejné části
webu, můžete zvolit úroveň přístupu.
- **Řazení** Slouží k určení, kde se modul zobrazí ve vybrané pozici.
Například můžete mít v postranním panelu několik modulů a chcete, aby byl
tento modul nahoře nebo dole – případně někde mezi ostatními moduly
v postranním panelu. Zpočátku to může být trochu matoucí, protože pole
zobrazuje číslovanou pozici a název modulu. Název může patřit modulu, který
není publikován. Je důležité pamatovat, že nejnižší číslo bude nahoře
a nejvyšší číslo dole.
- **Poznámka** Pole poznámky může být užitečné například tehdy, když
používáte stejný typ modulu na několika místech.

### Karta Přiřazení v nabídce

Ve výchozím nastavení bude modul publikován **Na všech stránkách**.

Případně můžete z rozevíracího seznamu zvolit **Na žádných stránkách**,
**Pouze na vybraných stránkách** nebo **Na všech stránkách kromě vybraných**.
Poslední dvě možnosti vám zobrazí strom nabídek používaných na webu,
ve kterém můžete stránky vybrat/zrušit jejich výběr.

### Další nastavení

Karta **Pokročilé** obsahuje nastavení související s rozvržením modulu při
jeho výstupu.

Karta **Oprávnění** umožňuje určit, co mohou s modulem provádět jednotlivé
skupiny uživatelů.

## Publikování modulu

Až budete připraveni, vyberte tlačítko **Uložit a zavřít**.

Modul bude publikován v postranním panelu webu a zobrazí seznam odkazů
určený počtem měsíců nastaveným pro zobrazení v modulu.

![Příklad modulu Archivované články](../../../cs/images/modules/articles-archived-module/01-modules-archived-articles.png)

## Tipy

Čím více archivovaných článků máte, tím větší bude počet odkazů
zobrazených modulem. Vhodnější může být omezit počet odkazů pomocí kategorií
nebo můžete použít několik modulů Archivované články s odpovídajícími názvy.

*Přeložil openai.com*