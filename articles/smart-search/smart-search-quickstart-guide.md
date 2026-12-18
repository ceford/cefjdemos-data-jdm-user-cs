<!--
{
    "source": "https://docs.joomla.org/Smart_Search_quickstart_guide",
    "title": "Rychl\u00fd start Chytr\u00e9ho vyhled\u00e1v\u00e1n\u00ed",
    "description": " ",
    "author": ""
}
-->

## Souvislosti

Vyhledávání je součástí Joomly! od jejích počátků. Umožňovalo uživatelům vyhledávat v databázi slova nebo fráze a vracet výsledky v pořadí, v jakém byly nalezeny. Tato forma vyhledávání byla odstraněna a nahrazena Chytrým vyhledáváním, které předem indexuje významná slova a používá algoritmy hodnocení a filtrování, aby pomohlo vracet nejlepší výsledky. Chytré vyhledávání je v Joomle 4 a novějších ve výchozím nastavení povoleno.

### Buďte obezřetní

Pokud máte obsahové položky, které nejsou dostupné pro veřejné zobrazení, funkce automatického dokončování bude stále zobrazovat výrazy obsažené v těchto obsahových položkách. Samotné obsahové položky nelze zobrazit a nebudou uvedeny ve výsledcích vyhledávání, ale pokud je odhalení přítomnosti slova nebo fráze v obsahové položce s omezeným přístupem důvodem k obavám, měli byste automatické dokončování zakázat. Automatické dokončování zakážete následujícím postupem:

1.  Přihlaste se do rozhraní administrace.
2.  Vyberte **Komponenty → Chytré vyhledávání → Index**.
3.  Vyberte tlačítko **Možnosti** na panelu nástrojů.
4.  Na kartě *Chytré vyhledávání* změňte položku *Návrhy vyhledávání* z **Zobrazit** na **Skrýt**.
5.  Vyberte **Uložit a zavřít**.

## Příprava pluginů Chytrého vyhledávání

Aby se obsah zobrazoval ve výsledcích vyhledávání, musí být nejprve indexován některým z pluginů Chytrého vyhledávání. Joomla! obsahuje pluginy Chytrého vyhledávání pro články, kategorie, kontakty, zpravodajské kanály a štítky. Komponenty třetích stran mohou také obsahovat vlastní pluginy Chytrého vyhledávání. 

Před spuštěním indexeru doporučujeme zkontrolovat dostupné pluginy a zakázat všechny, které pro vaše stránky nebudou potřebné. Dostupné pluginy Chytrého vyhledávání zkontrolujete následujícím postupem:

1.  Přihlaste se do rozhraní administrace.
2.  Na panelu webu *Domovská stránka administrace* vyberte z panelu **Pluginy**. Nebo...
    - Z panelu Správa vyberte **Systém → Pluginy**.
3.  Filtrujte pluginy pomocí položky **finder** ze seznamu **- Vybrat typ -**.
4.  Projděte seznam pluginů a zakažte všechny, které pro vaše stránky nebudou potřebné, kliknutím na ikonu zelené značky/kroužku ve sloupci Stav u daného pluginu. Ikona by se měla změnit na šedý křížek/kroužek, což značí, že je plugin zakázán.

## Spuštění indexeru

Po kontrole pluginů vyhledávání je čas spustit indexer Chytrého vyhledávání. Ten prohledá obsah vašich webových stránek a vytvoří index, který návštěvníkům vašich stránek umožní rychlé a inteligentní vyhledávání. Indexer lze spustit dvěma způsoby:

* Z nabídky **Administrace → Chytré vyhledávání → Index**. To je vhodné pro menší weby.
* Z příkazového řádku. To je vhodné pro větší weby a nemělo by docházet k chybám způsobeným překročením časového limitu. Velmi velké weby však mohou skutečně potřebovat externí vyhledávací službu.

**Poznámka:** Chytré vyhledávání nebude vracet žádné výsledky, dokud nespustíte indexer. Obsah článků se znovu indexuje vždy, když je článek přidán nebo změněn. U ostatních typů obsahu může být nutné spustit indexer prostřednictvím rozhraní administrace nebo rozhraní příkazového řádku (CLI).

### Indexování z rozhraní administrace

1.  Přihlaste se do rozhraní administrace.
2.  V nabídce administrace vyberte **Komponenty → Chytré vyhledávání → Index**.
3.  Kliknutím na tlačítko **Index** na panelu nástrojů spusťte indexer. Načte se modální okno s informacemi o stavu indexeru a ukazatelem průběhu.

V závislosti na velikosti vašich stránek může dokončení indexování trvat několik minut až několik hodin. Indexer používá požadavky AJAX, aby celý proces dokončil v malých částech a zabránil překročení časových limitů a problémům s pamětí. Indexování je dokončeno, když ukazatel průběhu zmizí a modální okno se zavře.

### Indexování z CLI

Tato metoda vyžaduje přístup k souborovému systému vašich stránek prostřednictvím okna terminálu (příkazového shellu).

1. Otevřete okno terminálu.
2. Přejděte do složky cli v kořenovém adresáři vašich stránek.
3. Použijte následující příkaz:<br>
    php joomla.php finder:index
4. Po dokončení indexování přejděte v administraci na stránku Chytré vyhledávání: Indexovaný obsah.

## Indexovaný obsah

Stránka Indexovaný obsah uvádí veškerý indexovaný obsah. Pokud chcete, aby se konkrétní položky nezobrazovaly ve výsledcích vyhledávání, můžete jejich publikování v databázi Chytrého vyhledávání zrušit zaškrtnutím políčka vedle názvu položky a následným výběrem tlačítka Akce → Zrušit publikování. Publikování jednotlivých položek lze zrušit výběrem zelené ikony značky ve stavu.

**DŮLEŽITÁ POZNÁMKA**: Pokud vaše stránky obsahují velké množství obsahu nebo mimořádně velké obsahové položky, případně mají omezený prostor na disku, měli byste si přečíst informace o [Chytrém vyhledávání na velkých webech](jdocmanual?article=user/smart-search/smart-search-on-large-sites).

## Zpřístupnění Chytrého vyhledávání uživatelům webu

Nyní, když je index Chytrého vyhledávání připraven a funkční, musíte Chytré vyhledávání zpřístupnit uživatelům vašich webových stránek. Chytré vyhledávání nabízí dva způsoby, jak to provést:

### Rozhraní modulu

Smart Search obsahuje modul, který lze povolit a zobrazit tak jednoduchý vyhledávací formulář na libovolné stránce prakticky na libovolné pozici šablony. Modul Smart Search povolíte následujícím postupem:

1.  Přihlaste se do rozhraní administrátora.
2.  Vyberte položku nabídky **Obsah → Moduly webu**.
3.  Na panelu nástrojů seznamu modulů vyberte tlačítko **Nový**.
4.  Ze seznamu typů modulů vyberte modul **Smart Search**.
5.  Nakonfigurujte modul (minimálně):
    - Zadejte název
    - Vyberte pozici v šabloně
    - V případě potřeby upravte stránky, na kterých se má zobrazovat.
    - Další možnosti konfigurace modulu jsou popsány na obrazovce nápovědy modulu Smart Search.
6.  Publikujte modul výběrem tlačítka **Uložit** na panelu nástrojů.

### Rozhraní položky nabídky

Smart Search lze také zpřístupnit prostřednictvím položky nabídky Joomla, aby uživatelé mohli přejít přímo na hlavní vyhledávací formulář. Položku nabídky odkazující na Smart Search vytvoříte následujícím postupem:

1.  Přihlaste se do rozhraní administrátora.
2.  Vyberte položku nabídky **Nabídky → Hlavní nabídka**. Nebo ...
    - Pokud se nejedná o hlavní nabídku, vyberte příslušnou nabídku.
3. Na panelu nástrojů *Nabídky: Položky* vyberte tlačítko **Nový**.
4. Vyberte tlačítko **Vybrat** vedle pole *Typ položky nabídky*.
5. Ze seznamu typů položek nabídky vyberte možnost **Vyhledávání** v položce *Smart Search*.
6. Nakonfigurujte položku nabídky (minimálně) zadáním názvu nabídky a v případě potřeby úpravou nadřazené položky.
7. Publikujte položku nabídky výběrem tlačítka **Uložit** na panelu nástrojů.

## Filtry vyhledávání

Filtry vyhledávání lze použít k předběžnému filtrování vyhledávání zaměřeného na konkrétní obsah. Tyto filtry lze vybrat při konfiguraci instance modulu nebo položky nabídky Smart Search; uživatelé webu je vybrat nemohou. Chcete-li vytvořit nový filtr:

1. Přihlaste se do rozhraní administrátora.
2. Vyberte položku nabídky **Smart Search → Filtry**.
3. Vyberte tlačítko **Nový** a nový filtr pojmenujte.
4. Vyberte kritéria filtru pro jednotlivé taxonomie.
5. Vyberte možnost **Uložit a zavřít**.
6. Vytvořte novou instanci Smart Search v nabídce nebo modulu a vyberte filtr.

**Poznámka:** Zdá se, že tyto filtry nijak nemění možnosti výběru dostupné ve front-endu. Jejich užitečnost je proto sporná.

## Vyhledávané výrazy

Uživatelé vašeho webu budou v průběhu času vyhledávat širokou škálu výrazů a frází. Stránka Vyhledávané výrazy uvádí všechny zadané vyhledávané výrazy a počet vyhledávání každého z nich. Díky tomu můžete zjistit, co uživatelé nejčastěji vyhledávají. Přístup na tuto stránku získáte takto:

1. Přihlaste se do rozhraní administrátora.
2. Vyberte položku nabídky **Smart Search → Vyhledávané výrazy**.

Všechny výsledky vyhledávaných výrazů můžete vymazat výběrem tlačítka **Obnovit** v horní části stránky.

## Nastavení pluginů

Každý plugin Smart Search bude pravděpodobně obsahovat nastavení specifická pro komponentu, kterou podporuje. Pokud chcete omezit, co mohou uživatelé vašeho webu vybírat z hlediska taxonomií, musíte všechny pluginy nakonfigurovat konzistentním způsobem. Výchozí taxonomie pro výchozí obsah Joomla! jsou následující. Kromě toho můžete zvolit, zda se má vyhledávat v archivovaném obsahu.

- Jazyk
- Země
- Region
- Typ (články, kategorie, štítky)
- Autor
- Kategorie

Pokud jsou například všechny články vašeho webu napsány stejnou osobou, můžete ve všech pluginech Smart Search vynechat autora. Pokud je váš web kompletně napsán v jediném jazyce, dává smysl vynechat jazyk. Vynecháním taxonomií omezíte možnosti, které musí uživatelé vašeho webu při vyhledávání vybírat.

## Testování, testování, testování

Chcete-li Smart Search otestovat, přejděte na vytvořenou položku nabídky a zadejte dotaz do vyhledávacího formuláře nebo zadejte dotaz do jedné z instancí modulu Smart Search. Pokud byly pro zadané slovo nebo frázi nalezeny výsledky, zobrazí se jejich seznam. Pokud nebyly nalezeny žádné výsledky, zobrazí se zpráva, že nebyly nalezeny žádné výsledky. Pokud nebyly nalezeny žádné výsledky a systém obsahuje návrh vyhledávání na základě vašeho výrazu (pokud jste v konfiguraci Smart Search povolili Návrhy vyhledávání), navrhovaná vyhledávací fráze se zobrazí nad zprávou oznamující, že nebyly nalezeny žádné výsledky.

*Přeložil openai.com*