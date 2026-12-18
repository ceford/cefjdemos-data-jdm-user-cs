<!--
{
    "source": "https://docs.joomla.org/J4.x:Adding_a_New_Article",
    "title": "\u010cl\u00e1nek: Upravit \u2013 Obsah",
    "description": " ",
    "author": ""
}
-->

## Úvod

*Přidání článku* bylo popsáno v článku *Začínáme*. Toto je první ze série článků, které poskytují podrobnější informace o formuláři *Článek: Upravit*. Zabývá se kartou *Obsah* a některými aspekty editoru TinyMCE, výchozího editoru dodávaného s Joomla.

Následující snímek obrazovky zobrazuje formulář úprav s článkem, který již byl uložen.

![Formulář úprav obsahu](../../../cs/images/articles/article-content/01-articles-edit-content.png)

## Zadávání údajů

Formulář úprav článku obsahuje panely s kartami. U nového článku je ve výchozím nastavení vybrána karta **Obsah**. V opačném případě je vybrána naposledy otevřená karta.

### Pole Název

Pole **Název** je *povinné* a používá se všude, kde se zobrazuje název článku. Toto je jediné pole, které musí obsahovat nějaký text, aby bylo možné formulář úprav uložit.

Názvy by měly být krátké, ale výstižné vzhledem k obsahu článku, protože se zobrazují v seznamech a položkách nabídky, kde je omezený prostor.

Názvy nemusí být jedinečné, i když je nejlepší, pokud jedinečné jsou. Pokud například z rozevíracího seznamu *Uložit a zavřít* vyberete možnost *Uložit jako kopii*, proces ukládání uloží aktuální článek a vytvoří nový s číslem připojeným k názvu a aliasu. Číslo můžete z názvu odstranit, ale ne z aliasu, a kopii *Uložit*. Tím vzniknou dva články se stejným zobrazovaným názvem.

### Pole Alias

Pole *Alias* se obvykle ponechává prázdné. Při uložení článku se alias vygeneruje z názvu tak, že se všechna písmena převedou na malá a nealfanumerické znaky se nahradí pomlčkami.

Pokud název článku změníte, můžete alias odstranit a vygeneruje se nový. Pokud byl alias použit pro odkazování na článek v interních a externích odkazech, tyto odkazy přestanou fungovat. Proto je nejlepší alias starého článku neměnit.

### Karta Obsah – Text článku

Výše uvedený snímek obrazovky zobrazuje text článku v editoru WYSIWYG, který vypadá podobně jako textový procesor. Měli byste si však uvědomit, že text článku je uložen jako HTML a pole pro zadávání údajů je ve skutečnosti textové pole obsahující tento HTML kód. Můžete se o tom přesvědčit sami výběrem tlačítka *Přepnout editor* pod oblastí úprav. Editor je ve skutečnosti aplikace JavaScriptu, která znovu zobrazuje HTML, aby se dal snadno číst a upravovat.

#### Nepovolené značky a atributy HTML

Joomla i editor TinyMCE mají nastavení, která zakazují určité značky a atributy HTML. Výchozí seznam zakázaných prvků Joomla například obsahuje *iframe*, takže pokud se pokusíte tuto značku do článku vložit, bude při uložení bez upozornění odstraněna. Textové filtry se nastavují v části *Globální konfigurace*. Plugin TinyMCE obsahuje možnost *Použít textový filtr Joomla*. Pokud je nastavena na *Vypnuto*, uvádí *script,applet,iframe* jako *Zakázané prvky*.

#### Panely nástrojů editoru

Nad textovým polem se nacházejí řádky panelů nástrojů. Ve výchozím nastavení jsou zobrazeny dva. Ostatní lze zobrazit výběrem symbolu tří teček (...) na konci druhého panelu nástrojů. Panely nástrojů lze nakonfigurovat tak, aby se různým skupinám uživatelů zobrazovaly různé panely a jejich obsah.

Nástrojů je příliš mnoho na to, abychom zde popsali každý z nich. Vznikla by z toho hromada sena, ve které byste hledali jehlu. Prostě prozkoumávejte!

Některé funkce si však zaslouží bližší vysvětlení.

#### Obsah CMS

Toto tlačítko zobrazí rozevírací seznam, který umožňuje do článku vložit položky získané z jiného místa v CMS.

- **Článek** Tento odkaz zobrazí vyskakovací seznam článků. Vyberte článek, jehož odkaz chcete vložit do aktuálního článku.
- **Kontakt** Vloží do aktuálního článku odkaz na kontakt.
- **Pole** Vloží do článku pole. Zobrazuje se jako `{field 1}`.
- **Média** Vloží obrázek nebo soubor z vyskakovacího okna komponenty Média.
- **Nabídka** Vloží odkaz na položku nabídky z vyskakovacího seznamu položek nabídky.
- **Zalomit stránku** Zobrazí výzvu k zadání *Názvu stránky* a *Aliasu obsahu tabulky*. Tato funkce slouží k rozdělení dlouhých dokumentů na několik stránek.
- **Číst dál** Na pozici kurzoru se vloží oddělovač *Číst dál...*. Před výběrem zvolte zalomení mezi odstavci.

#### Externí odkazy

Položka **Vložit** na prvním panelu nástrojů obsahuje možnosti pro vložení položky *Odkaz...*, *Obrázek...* nebo *Média...*. Tyto možnosti slouží pro externí položky, proto mějte připravenu adresu URL použité položky.

### Karta Obsah – Nastavení

Karta **Obsah** je z větší části vyplněna editorem TinyMCE.

Vedle obsahu jsou pole pro správu publikování, způsobu a místa zobrazení
článku a toho, kdo jej po publikování může vidět. Ve většině případů lze tato
nastavení ponechat ve výchozích hodnotách.

1.  **Stav** *Publikováno*, *Nepublikováno*, *Archivováno* nebo *V koši* – výchozí
    hodnota je *Publikováno*.
2.  **Kategorie** Toto pole je *Povinné*, ale ve výchozím nastavení bude vybrána
    možnost *Nezařazené*. Kategorii můžete vybrat ze seznamu nebo zadat
    několik znaků z názvu kategorie, čímž zkrátíte seznam kategorií,
    ze kterých můžete vybírat.
3.  **Doporučený** Přepnutím mezi možnostmi *Ne* a *Ano* zobrazíte článek
    na domovské stránce, pokud používá rozvržení *Doporučené články*.
4.  **Přístup** Úroveň přístupu lze změnit a omezit tak článek na
    uživatelské skupiny přiřazené ke konkrétním *Úrovním přístupu*: *Veřejné*,
    *Hosté*, *Registrovaní*, *Speciální* nebo *Superuživatelé*.
5.  **Štítky** Začněte psát a vyhledejte a vyberte předem definované štítky,
    nebo můžete přidat nový tak, že jej zadáte a **stisknete klávesu Enter**.
6.  **Poznámka** Libovolný komentář k tomuto článku, který bude viditelný pod
    názvem na stránce se seznamem článků.
7.  **Poznámka k verzi** Přidejte komentáře označující, co se v této verzi
    změnilo. Zobrazuje se v modálním dialogu *Verze* a po uložení se pole
    znovu vyprázdní.

### Další karty

**Nemusí se zobrazit všechny následující karty**, protože správce webu může
některé skrýt, aby pomohl zachovat jednotné rozvržení článků na celém
webu. Mohou se také zobrazit další karty pro *Vlastní pole*, pokud byla
nastavena.

1.  **Obrázky a odkazy** umožňuje nastavit úvodní a doporučený obrázek
    a/nebo odkazy, které se zobrazí na předem definovaných pozicích. To může
    být použito, pokud se váš článek zobrazí v rámci blogu kategorie.
2.  **Možnosti** umožňuje určit rozvržení článku a související informace,
    jako je název, kategorie, štítky, údaje o publikování atd. Toto se
    obvykle nastavuje globálně, ale prostřednictvím těchto možností lze
    nastavení upravit pro konkrétní článek.
3.  **Schéma** je metoda pro přidání metadat k článku. Používají je
    roboti, lidé je však nevidí.
3.  **Publikování** umožňuje nastavit data a časy publikování a naplánovat
    publikování článku. Ve výchozím nastavení se článek po uložení publikuje
    okamžitě. Můžete také nastavit metadata článku.
4.  **Nastavení obrazovky úprav** umožňuje zobrazit nebo skrýt parametry
    článku.
5.  **Oprávnění** zobrazuje oprávnění jednotlivých uživatelských skupin,
    která určují, co lze nebo nelze provést.

Každá z těchto karet má vlastní samostatný článek.

## Uložení článku

Po přidání požadovaných informací a obsahu můžete článek uložit. V závislosti
na tom, co chcete v Joomla provést dále, existuje několik způsobů, jak to
udělat.

Článek můžete uložit volbou *Uložit* nebo *Uložit a zavřít*. Druhá možnost
obsahuje v rozevírací nabídce volby *Uložit a nový*, *Uložit do nabídky*
a *Uložit jako kopii*.

- **Uložit** Uloží článek a ponechá jej otevřený pro další úpravy.
  U delších článků je vhodné práci pravidelně ukládat.
- **Uložit a zavřít** Uloží článek a přejde na seznam článků. Tlačítko Uložit a zavřít má další
    možnosti v rozevírací nabídce:
    - **Uložit a nový** Uloží článek a poté otevře stránku **Články: Nový**.
      Tato možnost šetří čas při přidávání více článků.
    - **Uložit do nabídky** Uloží článek a otevře stránku **Nabídky: Nová položka**.
    - **Uložit jako kopii** Uloží článek a poté otevře stránku **Články: Upravit**
      s číslem v závorkách připojeným k názvu a se stejným číslem
      následujícím za pomlčkou, například -2, v poli aliasu. Název můžete
      změnit a alias nového článku, který již byl vytvořen, upravit nebo
      odstranit.

Systémová zpráva oznámí, že článek byl úspěšně uložen.

### Chyby při pokusu o uložení:

- Pokud jste nevyplnili povinná pole, zobrazí se červená chybová zpráva
  označující chybějící informace, které musíte doplnit.
- Chybová zpráva se zobrazí také v případě, že článek obsahuje alias, který
  již existuje. Tento problém můžete vyřešit úpravou pole aliasu.

## Tipy

- Pokud nejste superuživatel nebo administrátor, věnujte čas pochopení toho, jak je web nastaven. To, že jste článek uložili, ještě neznamená, že je na webu viditelný. Pokud se používají stránky blogu kategorií, přiřazením správné kategorie se článek zobrazí. V opačném případě je třeba článek přiřadit k položce nabídky. To můžete provést v článku nebo prostřednictvím nabídky administrace **Nabídky**.
- Snažte se, aby byly názvy článků krátké a konkrétní.
- I když je to možné, pokud na web přidává články několik uživatelů, vyhněte se vytváření nových kategorií a štítků přímo v článcích. Pravopisné chyby a rozdíly mohou snadno zabránit zobrazení článků na zamýšleném místě. Vytvářením kategorií a štítků na příslušných stránkách se seznamy zajistíte konzistenci v celém webu.
- V případě potřeby využívejte poznámky k článkům. Mohou být velmi užitečné, zejména pokud články přidává několik lidí.
- Ať už se v Joomle nacházíte kdekoli, můžete přidat článek, aniž byste přecházeli na domovský panel – použijte nabídku administrace Joomla.

*Přeloženo serverem openai.com*