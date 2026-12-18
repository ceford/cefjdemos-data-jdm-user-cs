<!--
{
    "source": "https://docs.joomla.org/J4.x:Module_and_Menu_Styles",
    "title": "Styly modul\u016f a nab\u00eddek",
    "description": " ",
    "author": ""
}
-->

## O kaskádových stylech

Výstup webové stránky vytvořené v systému Joomla! se skládá z HTML tagů s atributy stylu ve formě deklarací tříd. Například nadpis v článku může vypadat takto: `<h3 class="special-warning">Watch Out!</h3>`. 
Tento nadpis lze zobrazit větším písmem, s odlišnými barvami textu a pozadí a případně s rámečkem a ikonou varování. Styly tříd se definují v souboru user.css šablony, například takto:
```css
    h3.special-warning {
      color: #900;
      background-color: #fee;
      border: 1px solid #900;
      padding: 1rem;
      font-size: 2rem;
    }
```

Funguje to proto, že soubor stylů user.css se načítá jako poslední a všechny styly, které obsahuje, mají přednost před stejnými styly v dříve načtených souborech CSS. Styl `special-warning` se nevztahuje na ostatní tagy `<h3>`, ale pouze na ty s touto konkrétní třídou. V článku funguje proto, že název třídy zadáváte sami.

Co když ale chcete nastylovat modul nebo celou stránku? Můžete například použít různé barvy pozadí pro různé moduly nebo stránky. Nebo můžete nastavit nadpis úvodní stránky odlišně od nadpisů na ostatních stránkách. To vše lze provést přidáním názvů tříd ve formuláři pro úpravu modulu nebo položky nabídky. Styly tříd se poté zadají do souboru user.css.

## Styly modulů

Tento jednoduchý příklad použije vlastní styly pro modul Přihlášení a jeho název. Následující snímek obrazovky zobrazuje názvy stylů zadané na kartě Pokročilé ve formuláři úprav modulu Přihlášení. Třída modulu byla nastavena na `make-me-light-green` a třída záhlaví na `make-me-dark-green`. U názvů tříd můžete použít pomlčky nebo podtržítka, ale mezery oddělují různé názvy tříd.

![karta pokročilých nastavení formuláře úprav modulu Přihlášení s vlastní třídou](../../../en/images/template-tips/module-and-menu-styles/01-templates-edit-module-style.png)

V souboru user.css se používají následující deklarace stylů:
```css
    .make-me-light-green {
      background-color: #efe;
      border-color: darkgreen;
    }
    .make-me-dark-green {
      color: darkgreen;
      border-color: #264f71;
    }
```

Dávejte pozor na tečku (.), která se v CSS používá k definování třídy s daným názvem. Tečka se ve formuláři pro zadávání údajů modulu nesmí použít. Výsledek v tomto příkladu vypadá takto:

![vzhled webu s upraveným modulem a nástroji pro vývojáře](../../../en/images/template-tips/module-and-menu-styles/02-templates-edit-module-style-result.png)

Ve spodní části obrázku je panel Vývojářské nástroje prohlížeče s vybraným nadřazeným tagem `<div>` modulu Přihlášení. Můžete vidět, že vlastní styl třídy modulu byl připojen ke stylům, které již byly definovány v šabloně modulu. Na dalším řádku je tag `<h3>` také s vlastní třídou záhlaví připojenou k již definovaným stylům.

Tento styl modulu se vám možná bude, nebo nebude líbit! Jde však pouze o lekci o tom, jak to provést, nikoli o tom, co tvoří dobré barevné schéma!

## Styly stránek

Celkový vzhled stránky lze upravit několika způsoby.
Všechny fungují prostřednictvím formuláře Nabídky: Upravit položku:

- Karta Podrobnosti obsahuje možnost Styl šablony, ve které můžete vybrat konkrétní šablonu, která se má použít.
- Karta Rozvržení blogu obsahuje pole Třída úvodního článku a Třída článku, do kterých můžete zadat název třídy.
- Karta Možnosti obsahuje pole Zvolit rozvržení, ve kterém můžete vybrat z dostupných rozvržení pro všechny položky.
- Karta Typ odkazu obsahuje pole Třída odkazu, Třída ikony odkazu a Třída obrázku.
- Karta Zobrazení stránky obsahuje pole Třída stránky.

Tento článek se věnuje poslední položce v tomto seznamu. Co se stane, když do tohoto pole zadáte `make-me-aliceblue`? A do souboru user.css zadáte následující:
```css
    .make-me-aliceblue {
      background-color: aliceblue;
    }
```

Třída se přidá k tagu body stránky:

![vzhled webu s upravenou stránkou a nástroji pro vývojáře](../../../en/images/template-tips/module-and-menu-styles/03-templates-edit-page-class-result.png)

*Přeložil openai.com*

