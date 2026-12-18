<!--
{
    "source": "https://docs.joomla.org/J4.x:Favicons",
    "title": "Favikony",
    "description": " ",
    "author": ""
}
-->

## Favikony Joomla!

Favikony jsou malé ikony, které se zobrazují na kartě prohlížeče vedle
názvu vašeho webu. V horní části souboru index.php šablony jsou tři
instrukce pro načtení favikony do stránky:
```php
    // Browsers support SVG favicons
    $this->addHeadLink(HTMLHelper::_('image', 'joomla-favicon.svg', '', [], true, 1), 'icon', 'rel', ['type' => 'image/svg+xml']);
    $this->addHeadLink(HTMLHelper::_('image', 'favicon.ico', '', [], true, 1), 'alternate icon', 'rel', ['type' => 'image/vnd.microsoft.icon']);
    $this->addHeadLink(HTMLHelper::_('image', 'joomla-favicon-pinned.svg', '', [], true, 1), 'mask-icon', 'rel', ['color' => '#000']);
```

U šablony Cassiopeia bude Joomla hledat favikony v následujících
umístěních:

1.  **media/templates/site/cassiopeia/images** – nejsou tam, takže Joomla
    bude hledat v dalším umístění.
2.  **media/system/images** – tam jsou, takže je Joomla použije odtud.

Pokud chcete místo favikon Joomla používat vlastní favikony, nahrajte je
do prvního umístění:
**media/templates/site/cassiopeia/images**. Můžete to provést pomocí
formuláře Šablony: Přizpůsobit. Žádná aktualizace šablony Cassiopeia je
neovlivní.

Favikony se někdy používají ve větších velikostech a na jiných místech
než na kartě prohlížeče. Toto je například snímek části úvodní stránky
Firefoxu zobrazující některá oblíbená místa uživatele:

![příklady favikon z úvodní stránky Firefoxu](../../../en/images/templates/favicons/01-favicons-firefox-start-collection.png)

Všechny moderní prohlížeče podporují ikony SVG, takže by vytvoření ikony
SVG mělo být prioritou.

## O SVG

SVG je zkratka pro Scalable Vector Graphics (škálovatelná vektorová
grafika). Soubor SVG obsahuje text ve formátu, který definuje umístění a
tvary čar, barvy čar, barvy výplně a podobně. Následující snímek
obrazovky zobrazuje soubor *joomla-favicon.svg* otevřený v textovém
editoru. Čísla řádků vytváří textový editor. V souboru nejsou. Dlouhé
řádky představují křivky a pro účely zobrazení jsou zde zkráceny.

![textový obsah favicony Joomla](../../../en/images/templates/favicons/02-favicons-joomla-favicon-svg-text.png)

K vytvoření souboru SVG potřebujete použít vhodnou aplikaci, například
Inkscape. Rastrové grafické aplikace, jako jsou Photoshop nebo The GIMP,
nebudou fungovat. Pokud dáváte přednost návrhu ikony v rastrové grafické
aplikaci nebo máte existující rastrové grafické logo, které lze upravit
pro ikonu, můžete výsledný soubor PNG importovat do Inkscape a následně
jej obkreslit za účelem vytvoření souboru SVG. Obkreslený obrázek je po
obkreslení nutné odstranit!

Samotné vytvoření favicony SVG přesahuje rozsah tohoto článku. Vytvoření
standardního souboru *favicon.ico* ze souboru *joomla-favicon.svg* je
velmi jednoduché – řada webů to provádí online zdarma.

## Jak vytvořit favikony

Pokud chcete vytvořit vlastní favikony, nejlepším způsobem je vytvořit
favikonu SVG a poté pomocí online nástroje s ní jako vstupem vygenerovat
všechny ostatní formáty. V tomto příkladu je zapotřebí ikona pro šablonu
odvozenou od šablony s názvem Cassiopeia Green. Ikona musí být čtvercová
a ne příliš složitá, protože minimální velikost zobrazení je 16 × 16
pixelů. Některá zařízení vyžadují vyšší rozlišení, například 32 × 32 nebo
180 × 180, a Google doporučuje násobky 48 × 48 pixelů. Pokud začnete
s SVG, nemusíte si s ničím z toho dělat starosti – stačí vytvořit téměř
čtvercový obrázek s vhodným návrhem. V tomto příkladu budou faviconu tvořit
písmena *J4* v tmavě zelené barvě.

### Inkscape

Inkscape je bezplatná, open source, multiplatformní aplikace pro vektorovou
grafiku používaná pro práci se soubory SVG. Funguje v Linuxu, Macu i
Windows. Přejděte na stránky Inkscape (inkscape.org) a stáhněte si
verzi pro svou platformu. Následující ilustrace zobrazují obrazovku
Inkscape v průběhu následujících pokynů.

![inkscape s připravovanou faviconou](../../../en/images/templates/favicons/03-favicons-inkscape-favicon.png)

### Vytvoření SVG

1.  Spusťte Inkscape a nastavte okno na pohodlnou velikost: vyberte View /
    Zoom / Zoom Page
2.  Vyberte nástroj Text Tool označený písmenem A na levém panelu nástrojů
3.  Vyberte Arial, Normal, 48 a px
4.  Tažením vytvořte kdekoli na stránce ohraničovací rámeček
5.  Zadejte text: J4
6.  Vyberte View / Zoom Selection
7.  Vyberte Path / Object to Path – nedojde k žádné viditelné změně, ale
    slova již nejsou textem
8.  Vyberte File / Document Properties
9.  Vyberte Resize to Content
10. Pro lepší zobrazení oddalte náhled – ujistěte se však, že jsou všechna
    písmena stále vybraná
11. Nastavte výšku na stejnou hodnotu jako šířku. Zadejte ji!
12. Zavřete dialogové okno Document Properties
13. Znovu vyberte View / Zoom Page – znaky musí být vycentrované
14. Edit / Select All
15. Objects / Align and Distribute
16. Přesuňte výběr jako skupinu / Relative to Page / Center on horizontal
    axis – měli byste vidět, jak se J4 přesune do svislého středu
17. Vyberte položku Fill and Stroke vpravo – pravý panel obsahuje
    rozevírací seznam označený šipkou dolů
18. V panelu Fill and Stroke vyberte Fill a první vyplněný čtverec
19. V panelu RGB zadejte do pole RGBA vpravo dole hodnotu 006400ff –
    kód pro styl CSS *darkgreen*
20. File / Save
21. V dialogovém okně Save zadejte vhodný název souboru, například
    green-favicon-j4.svg
22. Vyberte vhodné umístění, například
    *~/Documents/joomla-dev/svgs*
23. V rozevíracím seznamu v dolní části formuláře vyberte
    Optimised SVG (*.svg*).
24. Vyberte *Save*
25. Ve formuláři Optimised SVG Output vyberte u všech výchozích nastavení
    *OK*
26. Zavřete SVG, na kterém pracujete – budete mít možnost uložit
    obrázek ve formátu Inkscape, ale to ve skutečnosti není nutné.

### Úprava SVG v textovém editoru

Spusťte svůj oblíbený textový editor a proveďte některé změny, které
nebyly v Inkscape možné.

1.  Otevřete nově vytvořený soubor SVG – všimněte si, že první řádek
    obsahuje specifikaci XML
2.  Druhý řádek můžete odstranit – jedná se o komentář obsahující Created with
    Inkscape
3.  Pokud je přítomen řádek obsahující informaci, že zde není žádný text,
    můžete jej odstranit
4.  Otevřete původní soubor joomla-favicon.svg – nachází se v adresáři
    *joomla_root/media/system/images*
5.  Zkopírujte blok stylů a vložte jej do svého SVG na řádek následující
    za deklarací SVG
6.  Zavřete původní soubor *joomla-favicon-svg*, abyste předešli jeho
    náhodným změnám
7.  V bloku stylů vlastního souboru SVG změňte `path {fill: \#000;}`
    na `path {fill: \#006400;}`, což je hodnota na řádku
8.  Z řádku odstraňte *fill="#006400"*
9.  Uložte soubor
10. Otevřete obrázek v prohlížeči. Ve Firefoxu je to File / Open
    File...

Obrázek byste měli vidět v prohlížeči. Příklad zobrazuje J4 o velikosti
47 pixelů na každé straně. Dalším krokem je vytvoření ostatních typů ikon,
které potřebujete, pomocí nově vytvořeného SVG jako předlohy.

### Online zpracování

Přejděte na web Real Favicon Generator.
K dispozici jsou i jiné weby, ale tento se zdá být obzvlášť komplexní.

1.  Vyberte tlačítko označené *Select your Favicon image*
2.  Web vám zobrazí Master Image. Také uvádí: *Your picture
    is not square (688x512). We can fix this by adding transparent
    margins*
3.  Vyberte tlačítko *Continue with this picture* pod obrázkem Master
    Image.
4.  Pro několik typů ikon jsou k dispozici podformuláře se světle modrým
    pozadím – vyplňte každý z nich a zkontrolujte, zda vám náhled vyhovuje.
5.  Pokud nevíte lépe, je nejlepší ponechat výchozí nastavení Favicon Generator
    Options. Výjimkou je:
6.  Path, vyberte možnost I cannot ... a zadejte:
    *media/templates/site/cassiopeia-green/images*
7.  Vyberte tlačítko *Generate your Favicons and HTML Code*
8.  Po krátké prodlevě se zobrazí nový formulář; vyberte tlačítko Download your
    package: *Favicon* package
9.  Uložte stažený soubor ...
10. Vyberte a zkopírujte blok odkazů a někam jej uložte.
11. Zavřete web pro online zpracování

Stažený soubor je *zip* obsahující 10 položek: *favicon.ico*,
*safari-pinned-tab.svg*, šest souborů PNG, *browserconfig.xml* a
*site.webmanifest*.

### Nasazení

Chcete-li používat standardní sadu faviconů Joomla, musíte ikony
přejmenovat a přesunout do adresáře
*joomla_root/media/templates/site/yourtemplate/images*:

- Hlavní obrázek SVG, *green-favicon-j4.svg*, musí být přejmenován na
  *joomla-favicon.svg*
- Stažený soubor *safari-pinned-tab.svg* je třeba přejmenovat na
  *joomla-favicon-pinned.svg*
- Stažený soubor *favicon.ico* stačí přesunout

### Blok odkazů

Dříve zkopírovaný blok odkazů obsahuje:

```html
<link rel="apple-touch-icon" sizes="180x180" href="media/templates/site/cassiopeia-green/images/apple-touch-icon.png">
<link rel="icon" type="image/png" sizes="32x32" href="media/templates/site/cassiopeia-green/images/favicon-32x32.png">
<link rel="icon" type="image/png" sizes="16x16" href="media/templates/site/cassiopeia-green/images/favicon-16x16.png">
<link rel="manifest" href="media/templates/site/cassiopeia-green/images/site.webmanifest">
<link rel="mask-icon" href="media/templates/site/cassiopeia-green/images/safari-pinned-tab.svg" color="#5bbad5">
<link rel="shortcut icon" href="media/templates/site/cassiopeia-green/images/favicon.ico">
<meta name="msapplication-TileColor" content="#ffc40d">
<meta name="msapplication-config" content="media/templates/site/cassiopeia-green/images/browserconfig.xml">
<meta name="theme-color" content="#ffffff">
```

Pravděpodobně jej nebudete muset použít!

*Přeložil openai.com*