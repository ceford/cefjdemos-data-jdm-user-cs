<!--
{
    "source": "https://docs.joomla.org/jdocmanual?manual=user&heading=seo&filename=seo-basics.md",
    "title": "Z\u00e1klady SEO",
    "description": " ",
    "author": ""
}
-->

## Definice

Optimalizace pro vyhledávače je proces zlepšování široké škály vlastností webu s cílem zlepšit jeho pozici ve výsledcích vyhledávání.

Proces optimalizace webu má mnoho aspektů, protože existuje řada faktorů, které ovlivňují, na jaké pozici se stránka ve vyhledávači umístí.

- Zajištění vhodné struktury obsahu pomocí sémantického HTML
- Zlepšování kvality obsahu jednotlivých stránek.
- Zajištění, aby web dokázal rychle zpracovávat požadavky.
- Povolení URL přívětivých pro vyhledávače, aby webová adresa stránek byla *čitelná pro člověka*.
- Přidání kontextového sémantického značkování pomocí dat Schema.

Zdroj: [Průvodce optimalizací pro vyhledávače (SEO)](https://developers.google.com/search/docs/fundamentals/seo-starter-guide)

## Struktura webu a popisné URL

V počátcích byly weby strukturovány jako jednotlivé soubory HTML v hierarchii stromu. Některé weby jsou takto strukturovány dodnes. CMS se liší. Jednotlivé stránky se sestavují z obsahu uloženého v databázových tabulkách. URL prvního a druhého typu se liší, například takto:

```
https://www.example.com/user/seo/seo-basics.html
https://www.example.com/index.php?option=com_jdocmanual&view=manual&manual=user&heading=seo&filename=seo-basics
```

Je zřejmé, že první URL se snadněji pamatuje a zadává. Vyhledávače jim dávají přednost.

V CMS Joomla lze URL prvního typu nastavit následujícím způsobem:

1. Vytvořte kategorii obsahu s názvem **User**.
2. Vytvořte kategorii obsahu s názvem **SEO**, která bude podkategorií *User*.
3. Vytvořte článek a přiřaďte jej do kategorie *SEO*.
4. Vytvořte položku nabídky **User** typu **Category List*** s použitím kategorie *User*.
5. Vytvořte položku nabídky **SEO** typu **Category List** s použitím kategorie *SEO*.
6. Nastavte funkce SEO systému Joomla v části *Globální konfigurace*.

Otestujte svou SEO URL: přejděte prostřednictvím seznamů User a SEO na stránku Základy SEO. Drobečková navigace by měla zobrazovat: `You are here: Home / User / SEO / SEO Basics`. Ne však v případě, že jste pro *SEO Basics* vytvořili položku nabídky typu Jeden článek!

## Omezte duplicitu

Problémem CMS je, že stejný obsah může být dostupný pod různými URL. Ve výše uvedeném příkladu budou fungovat obě URL (na tomto webu však ne), stejně jako `https://example.com/index.php?option=com_content&view=category&id=18&ItemID=17`. Vyhledávače by měly rozpoznat pouze jednu z nich a nastavit ji jako **kanonickou** URL. Kterou a jak?

Plugin **System - SEF** nabízí určitou pomoc. Obsahuje tři nastavení:

- **Doména webu** Pokud je váš web dostupný přes více než jednu doménu, zadejte zde preferovanou (někdy označovanou jako kanonická) doménu. **Poznámka:** `https://example.com` a `https://www.example.com` jsou různé domény.
- **Striktní zpracování index.php** Tato možnost umožňuje přísnější zpracování `index.php` v URL, pokud je v Globální konfiguraci povolena možnost **Používat přepisování URL**. Pokud URL stále obsahuje `index.php`, odstraní jej a příchozí požadavky s `index.php` přesměruje na verzi bez `index.php`.
- **Končící lomítko v URL** Vynutí v systému Joomla používání URL s koncovým lomítkem nebo bez něj. Po nastavení bude správná URL vynucena přesměrováním a tato možnost se použije pouze tehdy, když je vypnuta volba „Přidat příponu k URL“.

Jinak si přečtěte vysvětlení **kanonických značek** od [Daniela Morella](https://www.danielmorell.com/blog/how-to-create-joomla-canonical-tags).

## Kvalita obsahu

Pište zajímavě a srozumitelně. Dlouhé odstavce jsou často zahlcující a obtížně se čtou. Jednořádkové odstavce vypadají špatně! Možná by měly být skutečně odrážkami. Snažte se, aby odstavce měly přibližně tři řádky. Přečtěte si, co jste napsali, a odstraňte všechna nepotřebná slova.

Udržujte svůj obsah aktuální a vyhněte se kopírování informací z jiných webů. Pokud je to možné, ověřte svůj obsah.

### Sémantické HTML

Obsah by měl sestávat z hierarchie nadpisů a odstavců s dalšími prvky podle potřeby (seznamy, tabulky a podobně). Nezaměňujte strukturu se vzhledem – nepoužívejte tedy nadpis k vytvoření tučného textu ani tučný text k vytvoření nadpisu. Toto je příklad sémantického značkování článku:

```html
  <h2>Using headings</h2>
  <p>This is an article about the importance of headings.</p>

  <h2>Why use headings?</h2>
  <p>It is important to use headings so that search engine bots can tell what
  is an <strong>important</strong> part of your article.</p>

  <h3>Types of headings</h3>
  <p>You can use set types of headings, but they should be ordered, and
  structured, within your page.  H1 will be the page title inserted by Joomla,
  with H2 being used for sub-headings of the page.  Any headings within your
  sub-headings should cascade using H3, H4, and H5 as appropriate.</p>

  <h2>Is it hard to implement headings?</h2>
  <p>It is really easy to implement headings, you just use the appropriate
  HTML code.</p>
```

Všimněte si, že *titulek* článku se v případě potřeby stane nadpisem `<h1>`, proto jej nepoužívejte v těle článku.

## Předvídejte hledané výrazy

Volte pro své stránky a nadpisy v rámci stránek výstižné názvy. Pokud například nevíte, co je *sémantické HTML*, nebo chcete o tomto tématu více informací, právě tato slova byste zadali do vyhledávače. Zamyslete se nad lidmi, kteří by se mohli zajímat o poskytované informace. Co budou hledat? Názvy a nadpisy však udržujte poměrně krátké – některé zdroje uvádějí nejvýše 60 znaků.

## Pozor na reklamy

Nic neodradí návštěvníky webu více než reklamy, které se objevují tu a tam a všude možně a přímo před očima přesouvají skutečné informace. Reklamy, které se každých několik sekund mění, jsou také otravné a zatěžují zdroje koncových uživatelů. Mnozí budou používat blokátory reklam!

## Pozor na odkazy

Odkazy jsou požehnáním i prokletím! Mohou ovlivnit hodnocení SEO vašeho webu pozitivně i negativně v závislosti na tom, zda odkazujete na důvěryhodné, nebo nedůvěryhodné zdroje. A je třeba se o ně starat. Můžete mít odkazy na interní nebo externí články, které zmizely, obsahují zastaralé informace nebo již nejsou relevantní. Nejlepší rada: odkazujte, pokud cílová stránka přináší návštěvníkům vašeho webu skutečný užitek, a použijte atribut odkazu `nofollow`, pokud nechcete, aby byl cílový web spojován s vaším webem.

K dispozici je mnoho nástrojů pro kontrolu odkazů, některé jsou zdarma nebo s freemium modelem a jiné placené, často jako součást služby pro monitorování webu.

## Název a popis stránky

V `<head>` každé stránky by měl být tag `<title>` a tag `<description>`. Joomla velmi usnadňuje nastavení odlišného názvu pro každou stránku. Bohužel také velmi usnadňuje opomenutí nastavit vhodný název a popis na každé stránce.

Jako příklad si vezměme výše zmíněnou stránku se seznamem kategorií **SEO**. Zdrojový kód stránky obsahuje v `<title>` text **SEO** a `<description>` chybí. Ve formuláři **Menus: Edit Item** pro tuto položku nabídky se nachází karta **Page Display** s polem **Browser Page Title**. Zadejte tam `SEO - List of Articles` a právě tento text se zobrazí v tagu `<title>` a na kartě prohlížeče.

Na kartě **Metadata**, když je pole **Meta Description** nastaveno na `List of articles on Search Engine Optimisation.`, se přesně tento text zobrazí v poli `<description>`. Popis se někdy používá spolu s názvem stránky ve výsledcích vyhledávání, proto se vyplatí, aby byl relevantní.

Další informace:
* Článek v časopise: [Joomla SEO title tags](https://magazine.joomla.org/all-issues/september/joomla-seo-title-tags)
* [Prozkoumejte jádro: nativní možnosti SEO](https://magazine.joomla.org/all-issues/june/explore-the-core-native-seo-options)

## Optimalizace obrázků

Je samozřejmé, že atraktivní obrázky mohou web výrazně vylepšit. Příliš mnoho příliš velkých obrázků však vede k postihům v oblasti SEO. Zde je několik tipů:

- Umístěte obrázky vedle textu, který ilustrují.
- Používejte popisný text **alt**.
- Pro názvy obrázků používejte slova oddělená pomlčkami, například cat-on-hot-tin-roof.jpg.
- Používejte správný typ obrázku pro daný účel: png pro plakáty, jpg pro fotografie.
- Používejte responzivní obrázky – existuje [plugin pro Joomlu](https://responsive-images.dgrammatiko.dev/), který dynamicky vytváří verze obrázků png a jpg ve formátu webp a v několika velikostech.

*Přeložil openai.com*