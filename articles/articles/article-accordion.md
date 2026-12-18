<!--
{
    "source": "https://guide.joomla.org/how-to-guides/native-accordions",
    "title": "\u010cl\u00e1nek: Upravit \u2013 Akordeon",
    "description": " ",
    "author": ""
}
-->

> Akordeon je vertikálně uspořádaná sada interaktivních nadpisů, z nichž každý obsahuje název a úryvek obsahu. Nadpisy fungují jako ovládací prvky, které uživatelům umožňují zobrazit nebo skrýt související části obsahu. Akordeony se běžně používají ke snížení potřeby posouvání při prezentaci více částí obsahu na jedné stránce.

Mezi případy použití patří:

- Často kladené otázky a dokumentace nápovědy
- Dlouhé články s volitelnými podrobnými částmi
- Příklady kódu nebo pokyny ke konfiguraci
- Rozvržení obsahu vhodné pro mobilní zařízení

## Příklad

Zde je příklad z popisu rekreačního domu:

<div class="p-2 border border-1">
<details>
    <summary>Popis nemovitosti</summary>
    <p>Na izolovaném ostrově s nádhernými výhledy...</p>
</details>

<details>
    <summary>Mapa umístění</summary>
    <p>![Ostrov pokladů](../../../en/images/articles/article-accordion/01-location-map.png)
</p>
</details>
</div>

Jednotlivé akordeony v řadě mohou být otevřené nebo zavřené. Exkluzivní akordeony se sdíleným atributem name zavřou otevřený akordeon, když je vybrán jiný akordeon.

### Využívá nativní HTML

Funkce akordeonu využívá standardní HTML prvky pro zobrazování a skrývání obsahu:

- `<details>` definuje sbalitelný kontejner
- `<summary>` poskytuje viditelný přepínač

Tyto prvky jsou součástí specifikace HTML a podporují je všechny moderní prohlížeče. Funguje všude, kde Joomla vykresluje HTML — v článcích, modulech a vlastních polích.

Před rokem 2024 se akordeony často implementovaly pomocí JavaScriptu a ručně vytvářených atributů přístupnosti, které se obtížně skládaly a často byly vynechány.

### Ve výchozím nastavení přístupné

Pomocí `<details>` a `<summary>`:

- Stav otevření a zavření je automaticky zpřístupněn.
- Chování při přesunu fokusu je ve výchozím nastavení správné.
- Čtečky obrazovky správně oznámí ovládací prvek.

## Jak vložit akordeon pomocí TinyMCE

Ikona akordeonu je v TinyMCE dostupná od Joomly 5.2. Pokud ve své sadě nástrojů není k dispozici, je třeba upravit plugin TinyMCE. Vyberte sadu nástrojů a přetáhněte ikonu Akordeon ze seznamu dostupných nástrojů na vhodné místo v nástrojích vybrané sady. Následující snímek obrazovky zobrazuje dostupnou ikonu Akordeon ohraničenou červeně a vloženou ikonu ohraničenou zeleně.

![Snímek obrazovky formuláře pro úpravu pluginu TimyMCE](../../../en/images/articles/article-accordion/02-edit-tinymce-plugin.png)

Uložte formulář pro úpravy a poté přejděte do článku, vlastního modulu nebo jiné komponenty, která používá TinyMCE pro zadávání dat.

## Pracovní postup

1. Otevřete článek nebo vlastní pole HTML pomocí TinyMCE.
2. Zadejte nadpis nebo řádek textu.
3. Vyberte řádek textu a poté tlačítko Akordeon.
4. Přidejte obsah pod nadpis.
5. Uložte a zobrazte náhled výsledku.

Výběrem tlačítka *Přepnout editor* zobrazíte zdrojový kód HTML:

```html
<details class="mce-accordion" open="open">
<summary>Accordion Item 1</summary>
<p>Accordion body… The quick brown fox jumps over the lazy dog!</p>
</details>
```

Výchozí chování spočívá v tom, že akordeon je zobrazen jako *otevřený*, aby se zobrazil obsah těla akordeonu. Chcete-li akordeon zobrazit jako zavřený, odstraňte atribut `open="open"` ze značky details. K přepínání tohoto atributu slouží nástroj. Zobrazí se, když je vybrán akordeon:

![Úprava akordeonu v článku](../../../en/images/articles/article-accordion/03-edit-accordion.png)

### Exkluzivní akordeony

Jednotlivé akordeony lze umístit kamkoli do textu a jednotlivě je otevírat nebo zavírat. Někdy je žádoucí mít v kolekci souvisejících akordeonů otevřený pouze jeden akordeon; takové akordeony se společně označují jako exkluzivní akordeony. Toho lze dosáhnout přidáním společného atributu `name` ke značce details, jako v tomto příkladu:

```
<details class="mce-accordion" open="open" name="exclusive">
<summary>Accordion Item 1</summary>
<p>Some text for item 1.</p>
</details>
<details class="mce-accordion" name="exclusive">
<summary>Accordion Item 2</summary>
<p>Some text for item 2.</p>
</details>
```

Název může být libovolný vhodný řetězec, takže v jednom dokumentu můžete mít několik různých exkluzivních akordeonů. Zde je příklad:

<div class="p-2 border border-1 mb-3">
<details class="mce-accordion" open="open" name="exclusive">
<summary>Položka akordeonu 1</summary>
<p>Nějaký text pro položku 1.</p>
</details>
<details class="mce-accordion" name="exclusive">
<summary>Položka akordeonu 2</summary>
<p>Nějaký text pro položku 2.</p>
</details>
</div>

## Stylování akordeonů pomocí tříd Bootstrapu

Bootstrap poskytuje řadu pomocných tříd, například `color`, `padding`, `border` a `backgound`, které můžete zadat přímo do HTML. Příklad:

```html
<div class="p-2 border border-1">
<details class="mce-accordion" open="open" name="example">
<summary class="p-3 bg-primary-subtle border border-primary">Accordion Item 1</summary>
<p class="p-3 border border-1 bg-light">Some text for item 1.</p>
</details>
<details class="mce-accordion" name="example">
<summary class="p-3 bg-primary-subtle border border-primary">Accordion Item 2</summary>
<p class="p-3 border border-1 bg-light">Some text for item 2.</p>
</details>
</div>
```

Který se vykreslí takto:

<div class="p-2 border border-1 mb-3">
<details class="mce-accordion" open="open" name="example">
<summary class="p-3 bg-primary-subtle border border-primary">Položka akordeonu 1</summary>
<p class="p-3 border border-1 bg-light">Nějaký text pro položku 1.</p>
</details>
<details class="mce-accordion" name="example">
<summary class="p-3 bg-primary-subtle border border-primary">Položka akordeonu 2</summary>
<p class="p-3 border border-1 bg-light">Nějaký text pro položku 2.</p>
</details>
</div>

## Stylování akordeonů pomocí CSS

Prohlížeče používají pro prvky disclosure minimální výchozí stylování. CSS je místem, kde se projeví skutečná síla, a integrace Bootstrapu v Joomle s Cassiopeií je díky tomu obzvlášť elegantní.

### Nadpisy summary ve stylu tlačítka

```css
summary {
  display: flex;
  justify-content: space-between;
  align-items: center;
  background-color: var(--primary);
  color: var(--white);
  padding: .75rem 1rem;
  border-radius: .375rem;
}

details[open] summary {
  border-bottom-left-radius: 0;
  border-bottom-right-radius: 0;
}
```

### Přidání jednoduchého indikátoru otevření/zavření

```css
summary::after {
  content: "+";
  font-weight: bold;
}

details[open] summary::after {
  content: "–";
}
```

### Odstranění výchozího markeru prohlížeče

```css
summary::-webkit-details-marker {
  display: none;
}

summary {
  list-style: none;
}
```

### Přepsání a integrační strategie v Joomle

1. Přidejte CSS do vlastního stylopisu šablony
2. V případě potřeby omezte rozsah stylů (například .article-content details)
3. Pro dlouhodobou kompatibilitu používejte proměnné CSS Bootstrapu

Pokud se rozhodnete vytvořit přepsání rozvržení, zachovejte strukturu `<details>` a `<summary>`. Jejich nahrazení obecným označením `<div>` znamená, že budete muset znovu vytvořit přístupnost od základů.

## Zdroje

- [Vzorec akordeonu (sekce s funkcí zobrazení/skrytí)](https://www.w3.org/WAI/ARIA/apg/patterns/accordion/) z [příručky postupů tvorby ARIA](https://www.w3.org/WAI/ARIA/apg/)
- [Nativní akordeony v Joomle: přístupné, sémantické a přátelské k Bootstrapu](https://magazine.joomla.org/issues/2026/february-2026/native-accordions-in-joomla-accessible-semantic-and-bootstrap-friendly) od autora [Briana Teemana](https://brian.teeman.net)
- [Rychlý úvod do Bootstrapu](https://getbootstrap.com/docs/5.3/getting-started/introduction/)

*Přeložil openai.com*