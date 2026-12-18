<!--
{
    "source": "https://docs.joomla.org/J4.x:Home_Page_in_Different_Style",
    "title": "Domovsk\u00e1 str\u00e1nka v jin\u00e9m stylu",
    "description": " ",
    "author": ""
}
-->

## Domovská stránka webu

Domovskou stránku webu lze vybrat z libovolného typu položky nabídky
výběrem šedé ikony ve sloupci Domů v libovolném seznamu položek nabídky.
Zkuste provést změnu! Zobrazte změnu na svém webu v samostatné kartě
nebo okně prohlížeče. Snadno ji můžete zase vrátit zpět. Pokud chcete
výraznou domovskou stránku, můžete zvolit typ položky nabídky Jeden
článek, typ položky nabídky Blog kategorie, typ položky nabídky
Doporučené články nebo něco jiného.

Předpokládejme, že chcete své domovské stránce dát výrazný vzhled,
který se trochu liší od všech ostatních stránek na vašem webu. Existuje
mnoho různých metod, jak vzhled domovské stránky přizpůsobit:

- Pomocí modulů přiřazených pouze domovské stránce.
- Pomocí vlastních stylů.
- Pomocí přepsání nebo rozvržení šablony.
- Pomocí samostatné šablony nebo odvozené šablony použité pouze pro
  položku nabídky domovské stránky.
- Další možnosti...?

## Příklad: Ukázková data Cassiopeia

Ukázková data Cassiopeia vytvoří domovskou stránku pomocí typu položky
nabídky **Doporučené články**. Je uspořádána tak, jak je znázorněno na
snímku obrazovky níže (u jednotlivých článků byly provedeny některé
drobné změny, aby byl snímek obrazovky přehlednější).

![domovská stránka používající Cassiopeia a ukázková data](../../../en/images/template-tips/home-page-in-different-style/01-templates-home-page-style-cassiopeia-sample-data.png)

Takto je rozvržení vytvořeno:

### Modul obrázku

Velký obrázek pod lištou nabídky je ve vlastním modulu s názvem Obrázek,
který je v šabloně Cassiopeia přiřazen k pozici banner

![vlastní modul použitý ve stylu ukázkových dat](../../../en/images/template-tips/home-page-in-different-style/02-templates-home-page-style-custom-module-image.png)

Na kartě Přiřazení nabídky je modul přiřazen pouze domovské stránce:

![karta přiřazení nabídky vlastního modulu](../../../en/images/template-tips/home-page-in-different-style/03-templates-home-page-style-custom-module-menu-assignment.png)

Obrázek na pozadí se vybírá na kartě Možnosti ve formuláři úprav modulu
Vlastní.

Na kartě Rozšířené / v poli Rozvržení je vybrána položka `banner`.
Rozvržení banneru je rozvržení šablony:

### Rozvržení šablony

Výchozí rozvržení modulu v souboru
`siteroot/modules/mod_custom/tmpl/default.php` nezobrazuje modul
požadovaným způsobem. Alternativní rozvržení se nachází v souboru
`siteroot/templates/cassiopeia/html/mod_custom/banner.php`. Protože
soubor `banner.php` není přítomen v kódu vlastního modulu, funguje jako
rozvržení, které můžete vybrat, nikoli jako přepsání, které se používá
vždy. V modulu Obrázek můžete vybrat výchozí rozvržení, uložit a znovu
načíst web, abyste viděli rozdíl. Přepněte zpět na rozvržení banneru a
znovu uložte, abyste obnovili běžné chování.

Přepsáním a rozvržením se věnují samostatné články.

### Modul Novinky

Pod velkým obrázkem jsou tři malé rámečky, každý s obrázkem a textem
pod ním. Jsou vytvořeny pomocí modulu Články – Novinky v pozici
top-a šablony. Modul je nastaven na zobrazení 3 položek. Jeho přiřazení
v nabídce je pouze domovská stránka. Na kartě Rozšířené je položka
Rozvržení nastavena na hodnotu horizontal a Styl modulu na hodnotu
noCard.

![modul novinek](../../../en/images/template-tips/home-page-in-different-style/04-templates-home-page-style-newsflash-module-image.png)

Tím je dokončeno vysvětlení, jak byla vytvořena domovská stránka
ukázkových dat Cassiopeia.

## Další možnosti

Možná budete chtít pokračovat a udělat ještě více. Jiná barevná paleta
pro domovskou stránku, vodoznak nebo vlastní rozvržení. Zde je několik
nápadů:

### Zobrazení stránky

Ve formuláři Nabídky: Upravit položku pro nabídku Domů vyberte kartu
Zobrazení stránky. Pole Třída stránky je obvykle prázdné. Cokoli sem
zadáte, se stane další třídou v

elementu stránky. Pokud například zadáte `fancyhome`, výsledkem bude na
výstupu domovské stránky pro tuto jednu stránku následující:
```html
<body class="site com_content wrapper-static view-featured no-layout no-task itemid-101 fancyhome has-sidebar-right">
```

Poté můžete vytvořit soubor user.css pomocí **Systém **→** Šablony
webu **→** Podrobnosti a soubory Cassiopeia**. Vyberte tlačítko
`Nový soubor` a vytvořte soubor user.css ve složce css. Poté zadejte
styly ve formuláři pro úpravu souboru user.css. Příklad:
```css
    .fancyhome {
      background-color: #f8fff8;
    }
```

Domovská stránka tak získá světle zelené pozadí. Pro světle modré pozadí
použijte \#f8f8ff; nebo \#ffffee pro světle žluté pozadí. Se stylem
fancyhome můžete dělat nejrůznější další věci, ale potřebujete dobré
znalosti CSS.

### Alternativní šablony úvodní stránky

Můžete nainstalovat alternativní šablony webu od dodavatelů šablon
třetích stran. Můžete také vytvořit odvozené šablony, které se chovají
podobně. V obou případech si můžete zvolit, která šablona bude výchozí
pro všechny stránky a která se použije pouze pro domovskou stránku.

- V nabídce administrace vyberte **Systém → Styly šablon webu**.
- Vyberte šablonu, kterou chcete použít pro domovskou stránku. Musí jít
  o jednu ze šablon, které nejsou vybrány jako výchozí šablona.
- Na kartě Přiřazení nabídky vyberte pouze položku nabídky Domů. Vše,
  co zde není vybráno, bude i nadále používat výchozí šablonu.
- Na kartě Rozšířené můžete vybrat některé možnosti, ty se však
  u jednotlivých šablon liší a zde se jim nevěnujeme.

Přizpůsobení Cassiopeia se věnují další články.

*Přeloženo webem openai.com*