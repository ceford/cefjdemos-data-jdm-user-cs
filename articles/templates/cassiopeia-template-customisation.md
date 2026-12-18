<!--
{
    "source": "https://docs.joomla.org/J4.x:Cassiopeia_Template_Customisation",
    "title": "P\u0159izp\u016fsoben\u00ed Cassiopeie",
    "description": " ",
    "author": ""
}
-->

## Úvod

Cassiopeia je šablona webu dodávaná s Joomla 4. Je to vynikající
univerzální **přístupná** a **responzivní** šablona. Uživatelé s
menšími znalostmi HTML a CSS ji mohou přizpůsobit pomocí možností šablony
a souboru *user.css*.

Následující ilustrace zobrazuje vzhled webu Joomla 4 s vytvořeným jedním
článkem a několika položkami nabídky.

![Zobrazení jednoho článku v Cassiopeii](../../../en/images/templates/cassiopeia-template-customisation/01-cassiopeia-customisation-article-view.png)

## Šablony: Upravit styl

Vzhled webu si můžete vyzkoušet otevřením formuláře Upravit styl.
Přejděte do **Systém → Šablony → Styly šablon webu** a ve sloupci Styl
vyberte název šablony Cassiopeia – Výchozí. Karta Pokročilé obsahuje
nastavení, která můžete upravit:

![Karta Pokročilé pro úpravu stylu Cassiopeie](../../../en/images/templates/cassiopeia-template-customisation/02-cassiopeia-customisation-edit-style.png)

Chcete-li možnosti vyzkoušet, otevřete v jednom panelu nebo okně
prohlížeče administrátorské rozhraní a ve druhém panelu nebo okně
rozhraní webu a po každé uložené změně mezi nimi přepínejte.

### Značka

- **Ano** je výchozí nastavení. Lišta s logem Cassiopeie obsahující logo
  nebo název značky se zobrazí s tmavým pozadím, ve výchozím nastavení
  modrým.
- **Ne** Lišta s logem se nezobrazí. Možnosti pro výběr loga, názvu a
  sloganu zmizí.

Výchozím obrázkem značky je slovo Cassiopeia jako obrázek v souboru SVG.
To se zobrazuje na první ilustraci výše.

Značku můžete nastavit na Ne, pokud chcete značku zobrazit ve vlastním
modulu HTML.

### Logo

- **Žádné** Použije se výchozí obrázkové logo Cassiopeie, pokud není
  definován název.
- **Obrázek loga** Vybrané logo se zobrazí místo loga Cassiopeie, i když
  je definován název.

### Název (alternativa k logu)

- **Název mé značky** Pokud je vyplněn a nevybrali jste obrázek loga,
  slova v poli Název se zobrazí, ale podtržená v horní modré liště.

### Slogan

- **Vždy k vašim službám** Pokud je vyplněn, slova v poli sloganu se
  zobrazí malým písmem pod obrázkem loga nebo názvem značky.

![Značka Cassiopeie se sloganem](../../../en/images/templates/cassiopeia-template-customisation/03-cassiopeia-customisation-brand-with-tagline.png)

### Schéma písem

- **Žádné** výchozí nastavení. Použije se rodina písem určená v šabloně
  stylů, což obvykle znamená, že web použije písma dostupná ve vašem
  vlastním počítači, na která jste zvyklí.
- **Jiná** Použije se rodina písem umístěná v hierarchii složek šablony
  nebo stažená z webu. Změněný vzhled textu na stránce uvidíte po
  opětovném načtení webu po změně této možnosti.

### Barevný motiv

- **Standardní** Tmavě modrá barva pozadí pro lištu značky a další prvky,
  například tlačítko Přihlásit se.
- **Alternativní** Vínová barva pozadí namísto tmavě modré.

![Alternativní barevné schéma Cassiopeie](../../../en/images/templates/cassiopeia-template-customisation/04-cassiopeia-customisation-alt-color-scheme.png)

### Rozvržení

- **Statické** výchozí nastavení. Maximální šířka je nastavena na
  1320px. Na širších obrazovkách se pouze zvětší okraj.
- **Plynulé** Neexistuje žádná maximální šířka.

Zobrazení na mobilním zařízení s úzkou obrazovkou:

![Mobilní zobrazení Cassiopeie](../../../en/images/templates/cassiopeia-template-customisation/05-cassiopeia-customisation-mobile-view.png)

### Přilepená hlavička

- **Ne** výchozí nastavení. Položky hlavičky a obsah se posouvají nahoru
  mimo výřez.
- **Ano** S výjimkou úzkých obrazovek zůstávají položky hlavičky pevně
  přichycené k hornímu okraji výřezu, zatímco položky obsahu se posouvají
  nahoru. Je to patrné pouze tehdy, když je obsah stránky vyšší než
  výřez.

### Odkaz Zpět nahoru

- **Ne** výchozí nastavení. Odkaz Zpět nahoru není k dispozici.
- **Ano** Pokud je obsah vyšší než výřez, zobrazí se v pravém dolním rohu
  stránky tlačítko označené šipkou nahoru. Jeho výběrem se posunete zpět
  na začátek stránky.

![Cassiopeia – zpět nahoru](../../../en/images/templates/cassiopeia-template-customisation/06-cassiopeia-customisation-back-to-top.png)

## Pozice šablony Cassiopeia

Při vytváření webu s Cassiopeií je velmi užitečné znát umístění pozic,
které můžete použít pro moduly. Některé jsou popisné, například *menu* a
*bottom-a*, ale dokud je nepoužijete, není zřejmé, kde se nacházejí.
Tato ilustrace by vám měla pomoci:

![Pozice šablony Cassiopeia](../../../en/images/templates/cassiopeia-template-customisation/07-cassiopeia-template-positions.png)

Vyzkoušejte následující:

### Přesunutí modulu nabídky do pozice *menu*

Nově nainstalovaný web Joomla 4 má nabídku v pozici *sidebar-right*, jak
je vidět na první ilustraci výše. Pro tento návod bylo přidáno několik
položek nabídky, z nichž jedna je nadřazenou položkou se dvěma
podřízenými položkami. Chcete-li tuto nabídku přesunout do pozice menu,
přejděte v nabídce administrátora na **Content **→** Site
Modules**. V seznamu jsou tři moduly včetně modulu Main Menu. Vyberte
jej a otevřete editační formulář Modules: Menu.

Na kartě Module změňte vpravo pole Position na Menu
\[menu\]. Uložte změny a podívejte se na výsledek v zobrazení webu.
Nabídka vypadá dobře, ale podřízené položky v ní nejsou.

V editačním formuláři nabídky vyberte kartu Advanced a posuňte se dolů
k poli Layout. Jedná se o rozevírací seznam se čtyřmi možnostmi.
Ve výchozím nastavení je vybrána možnost --From Module-- / Default.
Vyzkoušejte ostatní možnosti a prohlédněte si výsledek. (Nezapomeňte
v editačním formuláři kliknout na *Save* a v zobrazení webu stránku
znovu načíst.) Ani jedna z možností --From Module-- nezobrazuje
podřízené položky nabídky, ale obě možnosti --From Cassiopeia Template--
je zobrazují.

![Pozice nabídky Cassiopeia](../../../en/images/templates/cassiopeia-template-customisation/08-cassiopeia-customisation-menu-position.png)

Jaký je tedy rozdíl mezi možností **Collapsible**?

- Collapsible Dropdown: Na mobilních zařízeních s úzkou obrazovkou se
  nabídka až do výběru sbalí do ikony hamburgeru. Po výběru se rozbalí
  a zobrazí svislý seznam.
- Dropdown: Nabídka se vždy zobrazí jako svislý seznam.

### Přesunutí modulu nabídky do pozice *topbar*

Na kartě Module v editačním formuláři nastavte Position na Top Bar
\[topbar\] a prohlédněte si výsledek. Nastává zde problém – nabídka je
umístěna více vlevo než v pozici menu. Důvodem je, že pozice menu
a umístění loga mají třídu CSS *grid-child*, ale topbar ji nemá. To lze
opravit položkou v souboru *user.css*, jak je uvedeno níže.

## Přizpůsobení Cassiopeia

Co když vám nevyhovuje tmavě modrá barva pozadí záhlaví? Představme si,
že byste dali přednost tmavě zelenému motivu. K nápravě potřebujete
základní znalosti CSS. Přejděte na **System **→** Site
Templates **→** Cassiopeia Details and Files** a otevřete formulář
Template: Customise (Cassiopeia).

Níže uvedená ilustrace zobrazuje dvě skupiny složek. První skupinu tvoří
složky a soubory šablony, které byste neměli měnit, ale můžete do nich
přidávat. Zejména můžete do složky *html* přidávat HTML soubory
přepsání šablony. Druhá skupina obsahuje soubory médií šablony, které
byste neměli měnit. Do složky *css* však můžete přidat soubor
*user.css* a/nebo do složky *js* soubor *user.js*. Udělali byste to,
pokud byste chtěli provést několik jednoduchých změn vzhledu webu.

![Úprava souborů Cassiopeia](../../../en/images/templates/cassiopeia-template-customisation/09-cassiopeia-customisation-edit-files.png)

Všimněte si, že v nové instalaci Joomla není ve složce css přítomen
soubor ***user.css***. Tento soubor vytvoříte sami, abyste mohli
přepsat dříve definované styly. Pokud soubor ***user.css*** již
existuje, vyberte jej a otevřete editační formulář. Pokud neexistuje,
vytvořte jej nyní:

1. Vyberte tlačítko New File.
2. V modálním dialogu New File vyberte složku css, jinak se nový soubor
   objeví na nesprávném místě.
3. Do pole File Name zadejte user (malými písmeny a bez .css) a v poli
   File Type vyberte .css.
4. Soubor vytvořte kliknutím na tlačítko Create.

### Nadpisy

Pro začátek změňte barvu nadpisů na tmavě zelenou. Nadpisy jsou tagy
v rozsahu *h1, h2, h3, h4, h5* a *h6*. Do souboru *user.css* zadejte
definici stylu:
```css
    h1, h2, h3, h4, h5, h6 {
      color: darkgreen;
    }
```

Uložte změny a znovu načtěte web, abyste viděli výsledek. Nadpis stránky
nebo článku by měl být tmavě zelený. Pokud tomu tak není, zkontrolujte,
co jste zadali. Formálním jazykem dokumentace Joomla je britská angličtina,
proto se používá colour namísto color jako v americké angličtině.
V CSS však musí být color. Je interpunkce správná?

Méně zřejmé je, že některé jiné tagy než nadpisy lze stylovat tak, aby
vypadaly jako nadpisy. Přidejte tedy toto:
```css
    .h1, .h2, .h3, .h4, .h5, .h6 {
      color: darkgreen;
    }
```

Všimněte si, že úvodní tečka (.) je selektor třídy, například
Dummy H1 – v souboru CSS tedy tečka je, ale v názvu třídy nikoli.

### Pozadí záhlaví

Na kartě prohlížeče obsahující web otevřete vývojářské nástroje
prohlížeče, v tomto příkladu Firefoxu, a vyberte tag header.

![Vývojářské nástroje Cassiopeia](../../../en/images/templates/cassiopeia-template-customisation/10-cassiopeia-customisation-developer-tools.png)

Zobrazí se použité styly. Styl container-header je místem, kde jsou
nastaveny background-color a background-image. Tyto hodnoty je třeba
přepsat v souboru *user.css*. Vyzkoušejte toto:
```css
    .container-header {
      background-color: darkgreen;
      background-image: none;
    }
```

### Styl *topbar*

Pamatujete si poznámku o tom, že nabídka je v topbar příliš vlevo?
Důvodem je, že pro ni není nastavena maximální šířka a odpovídající
okraje. Do souboru *user.css* vložte toto, abyste problém opravili:
```css
    .container-topbar {
      max-width: 1320px;
      margin-left: auto;
      margin-right: auto;
    }
```

Toto je výsledný zelený motiv:

![Zelený motiv Cassiopeia](../../../en/images/templates/cassiopeia-template-customisation/11-cassiopeia-customisation-green-theme.png)

### Přístupnost

Upozorňujeme, že mezi barvami pozadí a popředí musí být dostatečný kontrast, aby byly splněny standardy přístupnosti webu. Kontrast můžete zkontrolovat v nástroji WebAIM Contrast Checker.  
Tmavě zelená je \#006400.

## Přepsání

Formulář **Šablony: Přizpůsobit (Cassiopeia)** na kartě **Vytvořit přepsání** zobrazuje seznam rozšíření, pro která můžete vytvořit přepsání. Všimněte si různých symbolů: vyberte symbol složky, chcete-li zobrazit seznam složek a souborů, které obsahuje; vyberte symbol více souborů, chcete-li okamžitě vytvořit přepsání pro dané rozšíření; vytvořená položka ze seznamu zmizí – vyberte kartu **Editor** a vyhledejte vytvořené přepsání ve složce *html*. Může být vytvořen více než jeden soubor – vytvořené soubory se zkopírují z původního rozšíření a jsou připraveny k úpravám. K tomu potřebujete znát HTML a PHP!

Toto je karta **Vytvořit přepsání**:

![Cassiopeia – vytvoření přepsání](../../../en/images/templates/cassiopeia-template-customisation/12-cassiopeia-customisation-create-overrides.png)

Pokud pouze experimentujete a přepsání ve skutečnosti nechcete, můžete *Zavřít* formulář pro úpravy, na panelu nástrojů vybrat tlačítko **Spravovat složky** a poté vybrat tlačítko **Odstranit** v dolní části modálního formuláře **Spravovat složky**.

Přepsání se ve skutečnosti týkají spíše přizpůsobení rozšíření než šablony Cassiopeia, což je ale jiné téma.

## Odvozené šablony

Pokud chcete provést rozsáhlejší změny vzhledu webu, můžete vytvořit odvozenou šablonu. Ta zkopíruje pouze malý výběr složek a souborů, které můžete upravit nebo do nich přidat, ale jinak bude nadále používat složky a soubory nadřazené šablony. Pomocí odvozených šablon můžete mít některé stránky s jednou barvou motivu a jiné stránky s druhou barvou motivu. Odvozeným šablonám se věnuje jiná část dokumentace. Toto je znázornění struktury souborů odvozené šablony Cassiopeia:

![Soubory odvozené šablony Cassiopeia](../../../en/images/templates/cassiopeia-template-customisation/13-cassiopeia-customisation-child-template-files.png)

*Přeložil openai.com*