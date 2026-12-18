<!--
{
    "source": "https://docs.joomla.org/J5.x:Add_a_class_selector_to_the_create_link_dialog",
    "title": "\u010cl\u00e1nek: Upravit \u2013 Styly odkaz\u016f",
    "description": " ",
    "author": ""
}
-->

## Popis

Vlastní třídy odkazů přidané do možností editoru TinyMCE umožňují rychle změnit odkaz v článku na tlačítko nebo přidat jiné vizuální efekty, aniž by bylo nutné přímo upravovat HTML kód.

### Postup použití výběru tříd

1. Na hlavním panelu přejděte do seznamu pluginů a najděte plugin TinyMCE.
2. Otevřete plugin TinyMCE a na vybrané kartě Plugin přejděte dolů na konec.
3. Přidejte třídy do *Seznamu tříd odkazů*. Například třídy Bootstrapu pro vytvoření stylových tlačítek. Možná bude nutné posouvat seznam zleva doprava nebo změnit zvětšení obrazovky, abyste na konci viděli tlačítka pro přidání, odebrání a změnu pořadí.
4. Uložte a zavřete.

![Nastavení tříd odkazů v TinyMCE](../../../cs/images/articles/article-link-styles/01-article-edit-link-style-tinymce.png)

Příklady šablon, které nativně používají Bootstrap, najdete v oficiální [dokumentaci Bootstrapu](https://getbootstrap.com/docs/5.3/components/buttons/)

Zde jsou některé třídy, které můžete použít pro varianty tlačítek Bootstrapu:

- `btn btn-primary` pro primární tlačítko
- `btn btn-secondary` pro sekundární tlačítko
- `btn btn-success` pro tlačítko úspěchu
- `btn btn-danger` pro nebezpečné tlačítko
- `btn btn-warning` pro varovné tlačítko
- `btn btn-info` pro informační tlačítko
- `btn btn-light` pro světlé tlačítko
- `btn btn-dark` pro tmavé tlačítko
- `btn btn-link` pro tlačítko odkazu

#### Alternativy obrysových tlačítek

Můžete také použít varianty obrysových tlačítek:

- `btn btn-outline-primary` pro obrysové primární tlačítko
- `btn btn-outline-secondary` pro obrysové sekundární tlačítko
- … (atd.)

#### Pro velikosti tlačítek přidejte tyto třídy

- `btn-lg` pro velké tlačítko
- `btn-sm` pro malé tlačítko

**Příklad:** `btn btn-dark btn-lg` (velké tmavé tlačítko)

## Vytvoření odkazu v článku

1. Otevřete článek a vyberte text, slovo nebo frázi, pro které chcete vytvořit odkaz.
2. Vyberte ikonu odkazu, která se zobrazí po označení textu.
3. Zadejte URL odkazu.
4. Dole v dialogovém okně pro vytvoření odkazu vyberte jednu z nakonfigurovaných tříd.
5. Uložte odkaz.
6. Uložte článek.
7. Zobrazte náhled článku.

![Použití stylu odkazu v článku](../../../cs/images/articles/article-link-styles/02-article-edit-link-style-apply.png)

A toto je příklad, kde byla pro tlačítko odkazu nastavena třída `btn btn-sm btn-outline-info` a propojený text je *Bootstrap*:

![Náhled vlastního tlačítka odkazu](../../../cs/images/articles/article-link-styles/03-article-edit-link-style-preview.png)

## Pokročilé použití: Použití vlastních tříd

Tato funkce není omezena na třídy Bootstrapu. Můžete také použít vlastní třídy CSS pro specifické potřeby. Můžete například před odkaz přidat ikonu s efektem při najetí kurzorem. Díky tomu lze odkazy snadno stylovat bez nutnosti upravovat zdrojový kód článku.
*Přeložil openai.com*

