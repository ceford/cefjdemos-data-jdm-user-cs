<!--
{
    "source": "https://docs.joomla.org/J4.x:How_To_Use_Content_Tags_in_Joomla",
    "title": "Zna\u010dky obsahu",
    "description": " ",
    "author": ""
}
-->

## Úvod

Značky poskytují snadný a efektivní způsob organizace a zobrazování obsahu. 
**Komponenta Značky** umožňuje používat jednotlivé značky napříč různými 
typy obsahu včetně článků, kategorií, kontaktů a kanálů novinek. Umožňuje také vytvářet nadřazené a podřazené značky.

Na rozdíl od **kategorií** Joomla, kde lze položce přiřadit pouze jednu kategorii,
lze jedné položce přiřadit více značek, přičemž přiřazení značek položkám není 
povinné.

Jakmile je položka označena konkrétní značkou, kliknutím na tlačítko značky
u obsahu zobrazujícího značky přejdete na stránku se seznamem
všech položek označených danou značkou. Z tohoto důvodu se značky často používají jako způsob zobrazení *filtrovaných* seznamů obsahu.

Značky lze přidávat na několika místech, což poskytuje flexibilitu při jejich vytváření.

## Co je třeba zvážit

Než začnete, zvažte účel značek na webu, zejména pokud budou obsah přidávat i další uživatelé. Pokud nejsou přidávány a spravovány správně, mohou se značky stát kontraproduktivními. Mezi běžné problémy patří přidávání nových nepotřebných značek autory obsahu a nesprávně napsané názvy značek.
Někteří správci webu mohou změnit oprávnění přístupu tak, aby nové značky mohli přidávat pouze určití uživatelé.

Následující snímek obrazovky zobrazuje značky použité na webu obsahujícím články o lokalitách světového dědictví UNESCO. V tomto případě má každá značka odlišnou barvu. 

![stránka se seznamem značek](../../../cs/images/tags/content-tags/01-tags-example.png)

Po vytvoření se značky zobrazí jako odkazy u označených položek. 
Styly a pozice značek jsou definovány šablonou webu. Často jsou stylizovány jako tlačítka nebo štítky.

Zobrazení značek lze vypnout u jednotlivých článků nebo u všech článků! Může se to zdát nelogické, ale jde o užitečnou funkci v případech, kdy se značky používají například k filtrování obsahu pro konkrétní účely.

## Seznam značek

- V nabídce administrace vyberte **Komponenty → Značky**.

Tento snímek obrazovky zobrazuje značky ve struktuře použité pro vícejazyčný web.
Každý jazyk má seznam značek s jazykovou značkou jako nadřazenou značkou. 
Nadřazená značka se používá v modulech *Oblíbené značky* a *Podobné značky*.

![stránka se seznamem značek](../../../cs/images/tags/content-tags/02-tags-list.png)

Bez ohledu na způsob vytvoření značek je najdete v tomto seznamu.

- Chcete-li vytvořit novou značku, vyberte na panelu nástrojů tlačítko **Nová**.
- Chcete-li upravit existující značku, vyberte její **Název**.

### Karta Podrobnosti značky

![formulář úprav značky, karta možností zobrazující třídy CSS Bootstrapu](../../../cs/images/tags/content-tags/03-edit-tag-details-tab.png)

- **Název** Toto je jediné *povinné* pole. 
- **Alias** Vytvoří se z názvu při uložení.
- **Popis** Vždy je nejlepší přidat popis. Zobrazuje se ve formulářích administrace a může být užitečný při používání velkého množství značek.
- **Nadřazená značka** Pokud značka nemá nadřazenou značku, ponechte nastavení *Žádná*. Nebo ze seznamu vyberte nadřazenou značku a vytvořte tak podřazenou značku.
- **Stav** Toto pole je ve výchozím nastavení nastaveno na *Publikováno*. Lze jej nastavit na *Nepublikováno*, *Archivováno* nebo *V koši*.
- **Přístup** Úroveň přístupu je ve výchozím nastavení Veřejná.
- **Poznámka** a **Poznámka k verzi:** V případě potřeby můžete přidat poznámky.
- **Uložit a zavřít** Pokud vytváříte více značek, můžete vybrat **Uložit a nová** a vytvořit novou značku.

### Karta Možnosti

- **Rozvržení** Na výběr může být několik rozvržení a vlastní rozvržení můžete vytvořit přepsáním šablony.
- **Třída CSS pro odkaz značky** Ve výchozím nastavení se značky zobrazují jako modré tlačítko. Zde můžete zadat třídy a přizpůsobit vzhled značek tak, aby měly různé značky různé barvy. Příklad: `bg-danger-subtle border border-danger` jsou třídy Bootstrapu, které vytvoří růžové tlačítko s červeným okrajem.
- **Náhledový obrázek a úplný obrázek** Nastavte obrázky pro značku – náhledový obrázek pro seznam značek nebo úplný obrázek pro stránku značky.

![formulář úprav značky, karta možností zobrazující třídy CSS Bootstrapu](../../../cs/images/tags/content-tags/04-edit-tag-options-tab.png)

### Karta Publikování

- Nastavte metadata stránky značky pro optimalizaci pro vyhledávače (SEO).

## Alternativní způsoby vytváření

### Z článku

Při vytváření nebo úpravě článku je možné přidávat nové značky. Na kartě Obsah článku zadejte do **pole Značky** název nové značky a stisknutím klávesy **Enter** značku uložte a přiřaďte ji k článku.

### Z kategorie

Značky lze přidávat při vytváření nebo úpravě kategorie. Na kartě **Kategorie** zadejte název značky do **pole Značky** a stisknutím klávesy **Enter** novou značku vytvořte a přiřaďte ji.

### Z kontaktu

Značky lze přidávat při vytváření nebo úpravě kontaktu. Na kartě 
**Nový/Upravit kontakt** zadejte název značky do **pole Značky** a stisknutím klávesy 
**Enter** novou značku vytvořte a přiřaďte ji. Nové značky můžete také přidávat při vytváření kategorií kontaktů.

### Z kanálu zpráv

Štítky lze přidat při vytváření nebo úpravě nového kanálu zpráv. Na kartě
**Nový/Upravit kanál zpráv** zadejte název štítku do pole **Štítky** a stisknutím
**Enter** nový štítek vytvořte a přiřaďte. Nové štítky můžete také přidat při
vytváření kategorií kanálů zpráv.

## Správa štítků

Kdekoli v Joomla přidáte nové štítky, všechny se zobrazí v seznamu štítků.
Pomocí seznamu štítků můžete štítky vyhledávat, otevírat a upravovat jejich nastavení.

Seznam můžete upravovat několika způsoby:

- Vyhledejte štítek pomocí části nebo celého jeho názvu či aliasu ve vyhledávacím poli.
- Změňte pořadí seznamu přetažením položek, abyste optimalizovali pořadí výstupu.
- Publikujte nebo zrušte publikování štítků pomocí tlačítka ve sloupci Stav.
- Vyberte jeden nebo více štítků a pomocí tlačítka **Akce** vybrané štítky publikujte, zrušte jejich publikování, archivujte, odemkněte nebo přesuňte do koše.
- Vyberte jeden nebo více štítků a pomocí tlačítka **Akce → Dávkové zpracování** nastavte jazyk nebo úroveň přístupu.

## Výstupy štítků

Jakmile na svém webu vytvoříte štítky, můžete je používat v obsahu a v modulech, jako jsou **Oblíbené štítky** a **Podobné štítky**. Následující příklady ukazují, jak mohou vypadat na webu používajícím výchozí **šablonu Cassiopeia**.

![štítky zobrazené v článku a v modulech oblíbených a podobných štítků](../../../cs/images/tags/content-tags/05-tag-modules-site-view.png)

Po výběru jednoho ze štítků budete přesměrováni na stránku, která obsahuje seznam
všech položek přiřazených ke konkrétnímu štítku:

![příklad použití štítků na webu s černým labradorem](../../../cs/images/tags/content-tags/06-items-with-cultural-site-tag.png)

Seznam položek je filtrovaným seznamem obsahu webu s vybraným štítkem.
K usnadnění vyhledávání položek s rostoucím seznamem je k dispozici pole filtru. 
Můžete také nastavit počet výsledků, které chcete zobrazit v jednom zobrazení.

## Konfigurace štítků

Jednotlivé štítky dědí nastavení z možností komponenty Štítky. Výběrem tlačítka
**Možnosti** na panelu nástrojů stránky se seznamem štítků zobrazíte dostupné výchozí
možnosti štítků.

Možnosti konfigurace komponenty Štítky lze přepsat na úrovni položky obsahu a/nebo položky nabídky.

## Tipy

- Nezapomeňte, že štítky se používají napříč více typy obsahu.
- K položce můžete přidat více než jeden štítek.
- Pokud si nejste jisti, použijte tlačítko Nápověda na panelu nástrojů.

*Přeložil openai.com*