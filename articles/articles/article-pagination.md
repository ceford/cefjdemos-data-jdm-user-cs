<!--
{
    "source": "https://docs.joomla.org/J4.x:Article_Pagination",
    "title": "\u010cl\u00e1nek: \u00daprava \u2013 str\u00e1nkov\u00e1n\u00ed",
    "description": " ",
    "author": ""
}
-->

## Dlouhé články

Jediným omezením délky článku v systému Joomla je velikost databázového
pole použitého k uložení textu článku. Ta je velmi velká!
Dlouhé články mohou obsahovat mnoho obrázků a jejich zpracování může
trvat dlouho, což může být nepohodlné pro čtenáře i web. Existuje tedy
jednoduchý mechanismus, který umožňuje rozdělit dlouhé články na
samostatné stránky s obsahem.

## Vložení konce stránky

Chcete-li přidat konce stránek, nejprve otevřete článek v textovém editoru,
jehož výchozím editorem je TinyMCE, a postupujte následovně:

- Umístěte kurzor na místo, kde má dojít ke konci stránky.
- V rozevíracím seznamu **Obsah CMS** vyberte položku *Konec stránky*.
- V dialogovém okně Konec stránky zadejte:
  - *Název stránky* – tento název bude připojen k existujícímu názvu stránky.
    Příklad: Stránka 2
  - *Alias obsahu* – tento text bude použit v obsahu. Příklad: Kapitola 2
- Vyberte tlačítko **Vložit konec stránky**.

![Dialogové okno konce stránky](../../../cs/images/articles/article-pagination/01-articles-edit-pagination.png)

- Opakujte postup pro každý konec stránky, který chcete vytvořit.
- Uložte článek a podívejte se na náhled nebo zobrazení webu.

![Zobrazení stránkování článku na webu](../../../cs/images/articles/article-pagination/02-articles-site-pagination.png)

## Úprava nebo přesunutí konce stránky

Konec stránky můžete vybrat a odstranit. Nelze jej však vyjmout a
vložit ani otevřít existující konec stránky ve formuláři Konec stránky.
Chcete-li tedy konec stránky přesunout nebo změnit, použijte editor
zdrojového kódu následujícím způsobem:

- Vyberte položku textového editoru **Nástroje -> Zdrojový kód+**.
- Editor zdrojového kódu zobrazí zdrojový kód HTML se zvýrazněním syntaxe.
- Posuňte se ke konci stránky, který chcete upravit nebo přesunout.
- Přesunutí konce stránky:
  - Vyberte a vyjměte řádek obsahující konec stránky.
  - Umístěte kurzor na nové místo a vložte vyjmutý řádek.
- Úprava:
  - Změňte text názvu a/nebo alternativní text podle potřeby.
- Vyberte **Uložit**.
- Uložte článek a podívejte se na náhled nebo zobrazení webu.

Editor zdrojového kódu se nachází ve vyskakovacím dialogovém okně:

![Editor zdrojového kódu](../../../cs/images/articles/article-pagination/03-articles-edit-pagination-source-code.png)

*Přeložil openai.com*