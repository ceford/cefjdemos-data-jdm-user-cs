<!--
{
    "source": "https://docs.joomla.org/J4.x:Setup_a_Multilingual_Site",
    "title": "Nastaven\u00ed v\u00edcejazy\u010dn\u00e9ho webu",
    "description": " ",
    "author": ""
}
-->

## Ukázková data

Joomla se dodává se dvěma sadami ukázkových dat: Blog a Vícejazyčné. Existuje
ještě třetí sada Testování, ale ta je určena pouze uživatelům pracujícím s
vývojovou verzí Joomla. Pokud máte existující web s články, nabídkami
a moduly, bude v principu podobný webu s nainstalovanými ukázkovými daty
Blog.

Na domovském panelu se u vícejazyčných ukázkových dat uvádí **Před
spuštěním se ujistěte, že máte nainstalovány alespoň 2 jazyky s jejich
jazyky obsahu a že nebyla nainstalována žádná ukázková data**. To vás
pravděpodobně přivede k vytvoření vícejazyčného webu ručním provedením
požadovaných kroků jeden po druhém. Jedná se o postup náchylný k chybám,
při kterém pravděpodobně uděláte chybu, zejména pokud používáte několik
jazyků. Chyby lze opravit, ale celý proces je poněkud zdlouhavý a může být
matoucí.

Tuto radu můžete ignorovat a k nastavení vícejazyčného webu použít
vícejazyčná ukázková data, pokud rozumíte tomu, jak později provést některé
opravy původních nabídek a modulů.

## Počáteční web

Nově nainstalovaný web Joomla má v pravém postranním panelu **Hlavní nabídku**.
Obsahuje jedinou položku nabídky s názvem **Domů** typu Významné články.
V pravém postranním panelu se také nachází **Přihlašovací formulář**.

Zpočátku nejsou k dispozici žádné významné články, takže hlavní část stránky
je prázdná.

## Ukázková data Blog

Pokud jste vytvořili vlastní obsah webu, **neinstalujte** ukázková data
Blog. Přesto si prosím přečtěte tuto část, abyste viděli, jak se liší.
V opačném případě:

- V části Vícejazyčná ukázková data na domovském panelu vyberte **Instalovat**.
  Kroky instalace se krátce zobrazí a poté zmizí.
- Měli byste si všimnout, že bylo nainstalováno několik nových nabídek (znovu
  načtěte stránku administrace a rozbalte nabídku Nabídky):
  - Hlavní nabídka Blog.
  - Spodní nabídka obsahující položky nabídky Přihlásit/Odhlásit.
  - Speciální nabídka zobrazená po přihlášení.
- Na horním stavovém panelu vyberte ikonu **Otevřít frontend**, případně
  znovu načtěte web, pokud je již otevřen na samostatné kartě.

Měli byste vidět rozvržení plné informací o významných článcích:

- Nahoře se nachází nová nabídka **Hlavní nabídka Blog** pro různá rozvržení blogu
  a články.
- V pravém postranním panelu se nacházejí moduly Přihlašovací formulář, Hlavní
  nabídka a kanál RSS Můj blog.
- Po přihlášení obsahuje pravý postranní panel Speciální nabídku s akcemi pouze
  pro administrátora.
- Položka **Domů** v Hlavní nabídce vede na rozvržení významných článků.
- Horní položka nabídky **Blog** vede na rozvržení blogu kategorie, které se
  poněkud liší od rozvržení významných článků.

Věnujte několik minut prozkoumání položek nabídky a typů informací,
na které odkazují.

## Instalace a publikování jazyků obsahu

Nejprve nainstalujte všechny jazyky, které hodláte používat. Pokud budete potřebovat
později nainstalovat další jazyk, budete muset konfigurační kroky pro
tento jazyk provést ručně jeden po druhém. Tomu se budeme věnovat jinde. V
tomto návodu byly během instalace Joomla k výchozímu jazyku webu,
angličtině, přidány francouzština, němčina a velština. Přidání jazyků po
instalaci:

- V nabídce administrátora vyberte **Systém **→** Instalovat jazyky**.
- U každého jazyka, který chcete používat, vyberte tlačítko **Instalovat**.

Nainstalované jazyky musí být **Publikovány**, aby byly dostupné. V
nabídce administrátora:

* Vyberte **Systém / Panel Správa / Jazyky obsahu**
* Ve sloupci Stav **publikujte** každý z jazyků, které chcete používat.

## Vícejazyčná ukázková data

Instalace vícejazyčných ukázkových dat má účinky, se kterými se budete
muset později vypořádat:

- Nabídky v pravém postranním panelu budou zrušeny. To znamená, že modul
  Hlavní nabídka bude zrušen a nebude existovat žádný odkaz na rozvržení
  významných článků. Pokud jste měli v Hlavní nabídce jiné odkazy, budou
  také nedostupné.
- Speciální nabídka bude zrušena. Poskytovala odkaz pro vytvoření
  nového příspěvku.

Vícejazyčná ukázková data poskytují následující další funkce:

- Kategorie článků pro každý jazyk.
- Článek nakonfigurovaný pro každý jazyk, ovšem s pseudotextem Lorem ipsum.
- Samostatná nabídka pro každý jazyk. Uvidíte je v seznamu
  **Administrátor **→** Nabídky**.
- Modul nabídky **Hlavní nabídka xx-YY** v pravém postranním panelu webu, kde
  xx-YY je kód jazyka, například en-GB.
- Položka nabídky **Hlavní** nyní vede na rozvržení blogu kategorie pro
  články ve vybraném jazyce. Obsahuje pouze jeden článek.
- V pravém postranním panelu se nachází modul **Přepínač jazyků**. Nemá název,
  aby nebylo nutné mít samostatný modul pro každý jazyk s přeloženými názvy.
  Výběr se provádí podle vlajky jazyka. Vyzkoušejte si jej.

Je třeba si všimnout jedné věci: slova dodávaná systémem Joomla budou
přeložena, například v drobečkové navigaci a přihlašovacím formuláři. Slova,
která zadají uživatelé, je třeba přeložit ručně, například Přihlašovací
formulář a Hlavní nabídka. Více o tom později.

## Oprava počátečních problémů

### Pořadí jazyků

Možná si všimnete, že přepínač jazyků obsahuje jazyky v opačném
abecedním pořadí. Chcete-li pořadí změnit:

- V nabídce administrace vyberte **Systém → Jazyky obsahu**.
- Pomocí ikon svislé elipsy přetáhněte jazyky do požadovaného
  pořadí.
- Znovu načtěte web a uvidíte, že přepínač jazyků nyní obsahuje jazyky
  v preferovaném pořadí.

### Pořadí modulů v pravém postranním panelu

Pořadí modulů v pravém postranním panelu je otázkou osobních
preferencí. Chcete-li pořadí změnit:

- V nabídce administrace vyberte **Obsah → Moduly webu**.
- Filtrujte podle **Pozice → sidebar-right**.
- Výběrem ikony sloupce pořadí zobrazte úchyty pro změnu pořadí
  (ikony svislé elipsy). Ikona záhlaví sloupce by měla být šipka
  směřující nahoru.
- Přetáhněte položky do tohoto pořadí:
  - Přepínač jazyků
  - Hlavní nabídka (všechny varianty – na pořadí nezáleží).
  - Speciální nabídka
  - Přihlašovací formulář
  - Archivované články
  - Syndikace

### Doporučené články

Původní hlavní nabídka je odpublikovaná, ale položku nabídky Domů, kterou
obsahuje, lze reprodukovat jinde. Nejpohodlnějším místem je horní nabídka.

- V nabídce administrace vyberte **Nabídky → Blog hlavní nabídky**.
- Na panelu nástrojů vyberte tlačítko **Nový**.
- Ve formuláři **Nabídky: Nová položka** zadejte **Název**, například
  **Doporučené**.
- V poli **Typ položky nabídky** použijte tlačítko **Vybrat**.
- V seznamu **Typ položky nabídky** vyberte **Články → Doporučené články**.
- Na panelu nástrojů vyberte **Uložit**.
- V poli **Pořadí** vyberte **- První -**.
- Na kartě **Rozvržení blogu** nastavte **Úvodní články** na hodnotu 3.
- Na panelu nástrojů vyberte **Uložit a zavřít**.

### Přiřazení modulu webu

Původní rozvržení stránky Domů s doporučenými články bylo vytvořeno
přiřazením vybraných modulů tak, aby se zobrazovaly pouze na této jediné
stránce. Novou stránku Doporučené je třeba přidat ke každému z těchto
modulů.

- V nabídce administrace vyberte **obsah → Moduly webu**.
- Najděte a vyberte položku **Obrázek**.
- Na kartě **Přiřazení nabídky** najděte v části **Blog hlavní nabídky**
  položku **Doporučené** a zaškrtněte ji.
- Na panelu nástrojů vyberte **Uložit a zavřít**.
- Najděte a vyberte položku **Nejnovější příspěvky**.
- Na kartě **Přiřazení nabídky** najděte v části **Blog hlavní nabídky**
  položku **Doporučené** a zaškrtněte ji.
- Na panelu nástrojů vyberte **Uložit a zavřít**.

## Znovu načíst web

Po opětovném načtení webu bude první položkou v horní nabídce odkaz
Doporučené vedoucí na rozvržení Doporučené články. Sousední položka Blog
představuje kompaktnější rozvržení blogu kategorie. Vyzkoušejte přepínač
jazyků. Text dodaný systémem Joomla v drobečkové navigaci a v
přihlašovacím formuláři se odpovídajícím způsobem změní. Doporučené
články nyní také obsahují jeden článek z vícejazyčných ukázkových dat,
a to ve vybraném jazyce. Může se nacházet na poslední stránce.

### Hybridní nebo čistě vícejazyčný web

V této fázi máte hybridní web: část obsahu je dostupná ve všech
jazycích a část obsahu je dostupná v konkrétním jazyce. Pokud chcete
čistě vícejazyčný web, budete muset zrušit publikování modulu Blog hlavní
nabídky a případně dalších modulů. V některých případech můžete chtít
vytvořit moduly specifické pro jednotlivé jazyky, například přihlašovací
formulář může mít verze s názvy Formulaire de connexion, Login Formular a
Ffurflen Mewngofnodi.

Co uděláte dále, je na vás!

## Původní hlavní nabídka

Váš původní modul Hlavní nabídka, který je nyní odpublikovaný, mohl
obsahovat další položky nabídky. Mohli byste jej publikovat. Háček je
v tom, že položka Domů odkazuje na stejné místo jako každá z jazykově
specifických stránek Domů, ale pouze v angličtině. Můžete to obejít
následujícím způsobem:

- V nabídce administrace vyberte **Nabídky → Hlavní nabídka**.
- Vyberte položku nabídky **Domů**.
- Vyberte kartu **Typ odkazu**.
- Nastavte možnost **Zobrazit v nabídce** na **Ne**.
- Na panelu nástrojů vyberte **Uložit a zavřít**.
- V nabídce administrace vyberte **Obsah → Moduly webu**.
- Najděte **Hlavní nabídku** a publikujte ji změnou šedého křížku na
  zelené zatržítko.

Viditelné položky v původní hlavní nabídce by nyní měly fungovat běžným
způsobem. Pokud hlavní nabídka nemá žádné viditelné položky, nebude
zobrazena.

## Přidání dalšího jazyka

Po počátečním nastavení vícejazyčného webu budete muset při přidání
dalšího jazyka jednotlivé kroky provést ručně jeden po druhém:

### Krok 1: Instalace jazyka

- V nabídce administrace vyberte **Systém → Instalovat → Jazyky**.
- V seznamu **Rozšíření: Jazyky** najděte požadovaný jazyk.
- Vyberte tlačítko **Instalovat**.
- Zobrazí se zpráva: **Instalace jazykového balíčku proběhla úspěšně.**

V této ukázkové sekvenci je dalším jazykem španělština.

### Krok 2: Publikování a změna pořadí

- V nabídce administrace vyberte **Systém → Správa → Jazyky obsahu**.
- Povolte nově nainstalovaný jazyk: výběrem tlačítka Stavu změňte
  šedý křížek na zelené zatržítko.
- Pomocí ikon svislé elipsy přetáhněte jazyky do požadovaného
  pořadí.

### Krok 3: Vytvoření nabídky

- V nabídce administrátora vyberte **Nabídky **→** Spravovat**.
- Na panelu nástrojů vyberte tlačítko **Nová**.
- Zadejte vhodný název nabídky a jedinečný název, například: Hlavní nabídka
  (es-ES) a mainmenu-es-es.
- Zadejte popis, například: Hlavní nabídka webu v jazyce
  španělština (es-ES).

### Krok 4: Přidání modulu nabídky

- V nabídce administrátora vyberte **Nabídky **→** Spravovat**.
- U nově vytvořené nabídky vyberte tlačítko **Přidat modul pro tuto nabídku**.
- Zadejte vhodný název, například: Hlavní nabídka es-ES
- Vyberte pozici: Sidebar-right
- Vyberte jazyk: španělština (es-ES)
- Vyberte **Uložit**.
- Seřaďte modul: v seznamu řazení vyberte položku, za kterou
  se má tato nová položka zobrazit.
- Vyberte **Uložit a zavřít**.

### Krok 5: Přidání kategorie

- V nabídce administrátora vyberte **Obsah **→** Kategorie**.
- Na panelu nástrojů vyberte tlačítko **Nová**.
- Zadejte vhodný název, například: Categoría (es-es)
- Vyberte správný jazyk: španělština (es-ES)
- Vyberte kartu **Asociace**.
- Pro každý jazyk vyberte kategorii. V každém případě je k dispozici pouze jedna možnost.
- Vyberte **Uložit a zavřít**.

### Krok 6: Přidání položky nabídky

- Vyberte **Nabídky **→** Hlavní nabídka (es-ES)**, nově vytvořenou nabídku.
- Na panelu nástrojů vyberte tlačítko **Nová**.
- Zadejte vhodný název, například: Página de inicio
- Pomocí tlačítka Vybrat na konci pole **Typ položky nabídky** vyberte
  typ položky.
- V rozbalovacím seznamu vyberte **Články **→** Blog kategorie**.
- V poli Vybrat kategorii použijte tlačítko Vybrat.
- V rozbalovacím seznamu kategorií vyberte kategorii Categoría (es-es).
- Nastavte pole **Výchozí stránka** na **Ano**.
- V rozevíracím seznamu **Jazyk** vyberte **španělština (es-ES)**.
- **Uložit a zavřít**

### Krok 7: Přidání článku

Snadným způsobem, jak přidat článek pro nový jazyk, je zkopírovat
existující článek.

- V nabídce administrátora vyberte **Obsah **→** Články**.
- Vyberte článek, který chcete zkopírovat, v tomto příkladu **Článek
  (en-GB)**.
- Ve formuláři **Články: Upravit** změňte název na **Článek
  (es-ES)**.
- Změňte **Kategorii** na **Categoria (es-es) (es-ES)**.
- Změňte **Jazyk** na španělštinu (es-ES)**.**
- V rozevíracím seznamu **Uložit a zavřít** na panelu nástrojů vyberte
  **Uložit jako kopii**. **Pozor!**
- Vyberte kartu **Asociace**.
- Pro každý jazyk vyberte článek, který má být asociován – odpovídající
  článek v daném jazyce.
- Na panelu nástrojů vyberte **Uložit a zavřít**.

## Přidání vícejazyčného článku

Předpokládejme, že chcete vytvořit článek v každém z vybraných
jazyků.

- V nabídce administrátora vyberte **Obsah **→** Články **→** +** nebo
  v seznamu článků vyberte na panelu nástrojů tlačítko **Nová**.
- Zadejte název článku, například **William Shakespeare**.
- Nastavte pole **Kategorie** na **Kategorie (en-gb) (en-GB)**.
- Nastavte pole **Jazyk** na **angličtina (en-GB)**.
- Zadejte **Text článku**, například z Wikipedie:

„William Shakespeare (pokřtěn 26. dubna 1564 – 23. dubna 1616) byl
anglický dramatik, básník a herec. Je obecně považován za největšího
spisovatele v anglickém jazyce a největšího dramatika na světě. Často je
nazýván národním básníkem Anglie a „bardem z Avonu“ (nebo jednoduše
„bardem“). Jeho dochovaná díla včetně spoluautorských prací zahrnují
přibližně 39 her, 154 sonetů, tři dlouhé narativní básně a několik dalších
veršovaných děl, u některýchž z nich není autorství jisté. Jeho hry byly
přeloženy do všech hlavních živých jazyků a hrají se častěji než hry
kteréhokoli jiného dramatika. Nadále je považován za pravděpodobně
nejvlivnějšího spisovatele v anglickém jazyce a jeho díla se stále studují
a nově interpretují.“

- Na panelu nástrojů vyberte **Uložit**.
- Vyberte kartu **Asociace**.
- Pro každý jazyk:
  - Vyberte tlačítko **Vytvořit**.
  - Ve vyskakovacím formuláři **Nový článek** zadejte přeložený název,
    **William Shakespeare**.
  - Nastavte kategorii odpovídající vybranému jazyku.
  - Do pole **Text článku** zadejte přeložený text (můžete
    vyzkoušet <a href="https://translate.google.com/"
    rel="nofollow noreferrer noopener">https://translate.google.com/</a>).
  - Vyberte **Uložit a zavřít**.
- Po vytvoření nového článku pro každý jazyk vyberte **Uložit
  a zavřít**.

## Hlavní nabídka

Pokud máte v hlavní nabídce odkaz na článek pro všechny jazyky a
později tento článek použijete jako základ pro související články v
jiných jazycích, budete muset změnit odkaz v hlavní nabídce. V opačném
případě povede přepnutí jazyků s vybraným článkem k chybě Stránka
nenalezena ve vybraném jazyce.

- V nabídce administrátora vyberte **Nabídky **→** Hlavní nabídka**.
- Vyberte položku nabídky, kterou potřebujete změnit, například
  **William
  Shakespeare**.
- Změňte pole **Jazyk** na **Angličtina (en-GB)**.
- Na panelu nástrojů vyberte **Uložit a zavřít**.

Pokud je v hlavní nabídce pouze tato jedna položka, modul při přepnutí
do jiných jazyků zmizí.

*Přeložil openai.com*