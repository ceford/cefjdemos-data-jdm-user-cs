<!--
{
    "source": "https://docs.joomla.org/J5.x:Schema_org",
    "title": "\u00davod do sch\u00e9mat",
    "description": " ",
    "author": ""
}
-->

## Rozšířené úryvky

Rozšířené úryvky (také známé jako *rozšířené výsledky*) jsou běžné výsledky vyhledávání Google se zobrazenými dalšími údaji. Tyto dodatečné údaje jsou obvykle sestaveny ze strukturovaných dat nalezených v HTML kódu stránky. Mezi běžné typy rozšířených úryvků patří recenze, recepty a události. Rozšířené úryvky mohou webovým stránkám pomoci vyniknout ve výsledcích vyhledávání, přilákat více kliknutí a poskytnout uživatelům lepší představu o obsahu ještě předtím, než na stránku přejdou.

Joomla implementuje rozšířené úryvky pomocí JSON-LD. Jedná se o zápis JavaScriptu vložený do značky `<script>` v elementu `<head>` stránky HTML. Značky nejsou vloženy mezi text viditelný uživatelem. Obsah úryvků se zadává do polí formuláře implementovaných pomocí zásuvných modulů.

## Schema.org

>Schema.org je společná komunitní iniciativa, jejímž posláním je vytvářet, udržovat a propagovat schémata pro strukturovaná data na internetu, webových stránkách, v e-mailových zprávách a dalších prostředích.

Strukturovaná data jsou standardizovaný formát pro organizaci a reprezentaci informací na webu. Poskytují způsob, jak popsat obsah a význam dat strukturovaným způsobem, což vyhledávačům a dalším aplikacím usnadňuje pochopení a zpracování těchto informací. Podrobnější informace najdete na [webu Schema.org](https://schema.org/).

## Implementace v Joomle

V Joomle se rozšířené úryvky generují pomocí značek strukturovaných dat založených na schématech Schema.org. Každý typ schématu je implementován jako samostatný zásuvný modul. To umožňuje modulárnější a rozšiřitelnější architekturu. Každý zásuvný modul odpovídá za generování značek schématu pro konkrétní typ obsahu, což poskytuje větší flexibilitu a více možností přizpůsobení. Díky tomu mohou vývojáři třetích stran snadněji přispívat k rozvoji funkcí Joomly pro strukturovaná data.

Začněte tak, že přejdete do nabídky **Systém -> Zásuvné moduly** a povolíte zásuvný modul *System - Schema.org*. Pokud tento zásuvný modul není povolen, ve formuláři pro úpravu článku nebude žádná karta Schema, i když jsou povoleny všechny jednotlivé zásuvné moduly.

![Seznam zásuvných modulů schémat](../../../cs/images/schemas/introduction-to-schema-org/01-schema-plugins-list.png)

### Úprava zásuvného modulu System - Schema.org

- **Základní typ** Zvolte, zda vaše webová stránka představuje organizaci, nebo jednu osobu.
- **Název** Zadejte název organizace nebo osoby, kterou webová stránka představuje.
- **Obrázek** Přidejte obrázek své společnosti nebo osobní obrázek.
- **Účty na sociálních sítích** Přidejte účty své společnosti nebo osobní účty na sociálních sítích. Kliknutím na zelené tlačítko se znaménkem plus přidáte do formuláře další řádky.
- Zvolte **Uložit a zavřít**.

![úprava zásuvného modulu System Schema.org](../../../cs/images/schemas/introduction-to-schema-org/02-edit-system-schema-org-plugin.png)

### Úprava článku

Přejděte na některý ze svých článků a vyplňte pole formuláře Schema. Pokud je *Typ schématu* nastaven na výchozí hodnotu *Žádný*, nejsou k vyplnění k dispozici žádná pole. Výběrem libovolného schématu zobrazíte seznam polí odpovídajících danému schématu. Následující snímek obrazovky znázorňuje článek s vybraným schématem Article:

![formulář schématu při úpravě článku](../../../cs/images/schemas/introduction-to-schema-org/03-schema-form-in-an-article.png)

### Výstup

Na webové stránce neuvidíte nic, co by se schématem souviselo. Pokud se však podíváte na zdrojový kód stránky, uvidíte položku skriptu, například v následujícím příkladu:

```json
	<script type="application/ld+json">{
    "@context": "https://schema.org",
    "@graph": [
        {
            "@type": "Organization",
            "@id": "http://localhost/jcms-testing/#/schema/Organization/base",
            "name": "Joomla Documentation Team",
            "url": "http://localhost/jcms-testing/"
        },
        {
            "@type": "WebSite",
            "@id": "http://localhost/jcms-testing/#/schema/WebSite/base",
            "url": "http://localhost/jcms-testing/",
            "name": "JCMS Testing",
            "publisher": {
                "@id": "http://localhost/jcms-testing/#/schema/Organization/base"
            }
        },
        {
            "@type": "WebPage",
            "@id": "http://localhost/jcms-testing/#/schema/WebPage/base",
            "url": "http://localhost/jcms-testing/index.php/en/article-en-gb",
            "name": "Article (en-gb)",
            "isPartOf": {
                "@id": "http://localhost/jcms-testing/#/schema/WebSite/base"
            },
            "about": {
                "@id": "http://localhost/jcms-testing/#/schema/Organization/base"
            },
            "inLanguage": "en-GB",
            "breadcrumb": {
                "@id": "http://localhost/jcms-testing/#/schema/BreadcrumbList/139"
            }
        },
        {
            "@type": "Article",
            "headline": "Article Schema Test",
            "description": "Latin text used to simulate layouts.",
            "author": {
                "@type": "person",
                "name": "Superman"
            },
            "@id": "http://localhost/jcms-testing/#/schema/com_content/article/1",
            "isPartOf": {
                "@id": "http://localhost/jcms-testing/#/schema/WebPage/base"
            }
        }
    ]
}</script>
```

Strukturovaná data můžete otestovat pomocí stránky Google [Testování strukturovaných dat](https://developers.google.com/search/docs/appearance/structured-data).

## Dostupné zásuvné moduly

| Zásuvný modul | Popis |
|--------|-------------|
| Zásuvný modul Article | Výchozí bod pro používání Schema.org |
| Zásuvný modul Blogposting | Pro obsah blogových příspěvků |
| Zásuvný modul Book | Pro obsah knih |
| Zásuvný modul Custom | Pro přímé zadání kódu JSON-LD |
| Zásuvný modul Event | Pro obsah událostí |
| Zásuvný modul JobPosting | Pro obsah pracovních nabídek |
| Zásuvný modul Organization | Pro obsah společností a organizací |
| Zásuvný modul Person | Pro obsah osob |
| Zásuvný modul Recipe | Pro obsah receptů |

*Přeloženo openai.com*