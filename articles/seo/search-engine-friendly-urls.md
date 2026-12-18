<!--
{
    "source": "https://docs.joomla.org/Search_Engine_Friendly_URLs",
    "title": "SEO p\u0159\u00e1telsk\u00e9 URL",
    "description": " ",
    "author": ""
}
-->

## Cesty a trasy

SEO přátelské URL dávají smysl lidem i vyhledávačům, protože vysvětlují
cestu ke konkrétní stránce, na kterou odkazují. **Cesta** je umístění souboru
ve stromu adresářů nebo jeho simulace v kódu. Interně se místní část
SEO přátelského URL (část za názvem domény) nazývá **trasa**. Vytváření
a zpracování SEO přátelských URL se proto označuje jako **směrování** a příslušný
kód se nazývá **směrovač**.

SEO přátelská URL lze aktivovat následujícími kroky:
* V **Globální konfiguraci**
    - nastavte možnost **SEO přátelské URL** na **Ano**.
    - Nastavte možnost **Používat přepisování URL** na **Ano**
    - Volitelné: Nastavte možnost **Přidat příponu k URL** na **Ano**.
* V kořenovém adresáři webu přejmenujte htaccess.txt na .htaccess, pokud používáte
server Apache, nebo si prostudujte externí dokumentaci pro NginX či jiné
servery.

Příklad směrování lze vidět na postupném vlivu těchto změn na URL stránky
kategorie typu Blog **Články** ve vzorových datech.

- Pokud jsou SEO přátelská URL v Globální konfiguraci vypnuta a .htaccess deaktivován, má
URL podobu `https://www.example.com/index.php?option=com_content&view=category&layout=blog&id=16&Itemid=125` a drobečková navigace zobrazuje:<br>
 *Nacházíte se zde: Domů / Vzorová rozvržení / Články*
- Pokud jsou SEO přátelská URL zapnuta, ale bez přepisování URL, změní se na:
  `https://www.example.com/index.php/sample-layouts/articles`
- Pokud jsou zapnuta SEO přátelská URL i přepisování URL a je aktivován soubor
  .htaccess, změní se na
  `https://www.example.com/sample-layouts/articles.html` (možnost Přidat příponu k URL
  je nastavena na Ano).

## Čísla v URL, která nejsou SEO přátelská

V části URL, která obsahuje `id=16&Itemid=125`, jsou čísla parametry
potřebné k nalezení interní URL a zobrazení požadované stránky. V tomto
případě je první číslo ID kategorie a druhé číslo je ID položky nabídky typu
Blog kategorie pro tuto kategorii.

*Přeložil openai.com*