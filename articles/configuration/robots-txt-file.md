<!--
{
    "source": "https://docs.joomla.org/Robots.txt_file",
    "title": "Soubor robots.txt",
    "description": " ",
    "author": ""
}
-->

## O robotech

Weboví roboti, známí také jako crawlery, weboví wanderers nebo pavouci, jsou
programy, které automaticky procházejí web. Kromě mnoha dalších využití je
vyhledávače používají k indexování webového obsahu.

Soubor robots.txt implementuje
[protokol vyloučení robotů](https://en.wikipedia.org/wiki/Robots_exclusion_standard),
který umožňuje správci webu definovat, které části webu nemají být kontrolovány
konkrétními uživatelskými agenty robotů. Přístup k obsahu veřejných stránek je
například obvykle povolen, ale přístup k adresářům cgi, soukromým a dočasným
adresářům, jejichž stránky nemají být indexovány, je často zakázán.

## Kam umístit soubor *robots.txt*

Standardní soubor *robots.txt* je součástí kořenového adresáře Joomly. Soubor
*robots.txt* musí být umístěn v kořenovém adresáři domény nebo subdomény a musí
se jmenovat `robots.txt`.

### Joomla v podadresáři

Soubor robots.txt umístěný v podadresáři není platný. Roboti tento soubor
hledají pouze v kořenovém adresáři domény. Pokud je web Joomla nainstalován
v podadresáři, například *example.com/joomla/*, soubor *robots.txt* **musí**
být přesunut do kořenového adresáře webu na adresu
*example.com/robots.txt*.

**Poznámka:** V souboru robots.txt **musí** být název podadresáře uveden před
všemi cestami Joomly, ke kterým má být přístup zakázán. Pravidlo pro zákaz
přístupu k adresáři `/administrator/` se například **musí** změnit na
`Disallow: /joomla/administrator/`.

## Obsah souboru Joomla *robots.txt*

Toto je obsah [standardního souboru Joomla robots.txt](https://raw.githubusercontent.com/joomla/joomla-cms/refs/heads/5.2-dev/robots.txt.dist):

```
# If the Joomla site is installed within a folder
# eg www.example.com/joomla/ then the robots.txt file
# MUST be moved to the site root
# eg www.example.com/robots.txt
# AND the joomla folder name MUST be prefixed to all of the
# paths.
# eg the Disallow rule for the /administrator/ folder MUST
# be changed to read
# Disallow: /joomla/administrator/
#
# For more information about the robots.txt standard, see:
# https://www.robotstxt.org/orig.html

User-agent: *
Disallow: /administrator/
Disallow: /api/
Disallow: /bin/
Disallow: /cache/
Disallow: /cli/
Disallow: /components/
Disallow: /includes/
Disallow: /installation/
Disallow: /language/
Disallow: /layouts/
Disallow: /libraries/
Disallow: /logs/
Disallow: /modules/
Disallow: /plugins/
Disallow: /tmp/
```

## Vyloučení robotů

Adresáře můžete vyloučit nebo robotům zablokovat přístup na svůj web přidáním
pravidla Disallow do souboru *robots.txt*. Chcete-li například robotům zabránit
v návštěvě adresáře */tmp*, přidejte toto pravidlo:

    Disallow: /tmp/

Viz také:

- [Blokování přístupu k vašemu obsahu](https://support.google.com/webmasters/topic/4598466?hl=en&amp;ref_topic=9427949)
  v centru nápovědy Google.

## Kontrola syntaxe

Ke kontrole syntaxe můžete použít validátor souborů *robots.txt*. Vyzkoušejte
jeden z těchto nástrojů:

- [Otestujte svůj <em>robots.txt</em> pomocí nástroje robots.txt Tester](https://support.google.com/webmasters/answer/6062598) u společnosti Google.
- [Kontrola souboru <em>robots.txt</em>](http://www.searchenginepromotionhelp.com/m/robots-text-tester/robots-checker.php) od Search Engine Promotion Help.

### Obecné informace

- [Web Robots Pages](http://www.robotstxt.org/) je hlavní web o souboru *robots.txt*.
- [Standard pro vyloučení robotů](http://www.robotstxt.org/orig.html) je původní standard.
- [Specifikace metaznačky Robots, data-nosnippet a X-Robots-Tag](https://developers.google.com/search/docs/advanced/robots/robots_meta_tag)

*Přeloženo openai.com*

