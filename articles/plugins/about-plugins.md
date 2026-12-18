<!--
{
    "source": "https://docs.joomla.org/jdocmanual?manual=user&heading=plugins&filename=about-plugins.md",
    "title": "O z\u00e1suvn\u00fdch modulech",
    "description": " ",
    "author": ""
}
-->

## Úvod

Zásuvné moduly jsou rozšíření Joomla!, která v reakci na spouštěč provádějí něco *na pozadí*. V současnosti existuje přibližně 160 základních zásuvných modulů ve více než 20 skupinách. Vývojáři třetích stran poskytují mnoho dalších. Následující obrázek zobrazuje začátek seznamu zásuvných modulů s délkou seznamu nastavenou na 5 pro účely snímku obrazovky.

![Seznam zásuvných modulů](../../../cs/images/plugins/about-plugins/01-plugins-list.png)

## Typy zásuvných modulů

Ve složce plugins vašeho webu uvidíte jednotlivé typy. Například uvidíte složku **content**, která obsahuje zásuvné moduly upravující obsah, a složku **user**, která obsahuje zásuvné moduly související s uživateli. Seznam můžete filtrovat podle typu nebo prvku, například *contact*, který může zahrnovat několik typů.

## Parametry zásuvných modulů

Zásuvné moduly mohou mít málo nebo mnoho parametrů. Například zásuvný modul *Obsah – Maskování e-mailů* nabízí výběr ze dvou metod maskování, zatímco zásuvný modul *Editory – TinyMCE* obsahuje dlouhý seznam volitelných parametrů. Všechny zásuvné moduly mají vhodné výchozí hodnoty. Často stačí konkrétní zásuvný modul podle potřeby pouze *Povolit* nebo *Zakázat*.

## Spouštění zásuvných modulů

Spouštění zásuvných modulů je vyvoláno *událostí*. Například kód, který připravuje článek k zobrazení, obsahuje události s názvy `onContentAfterTitle`, `onContentBeforeDisplay` a `onContentAfterDisplay`. Ty se používají k umístění uživatelsky definovaných polí na vybraná místa.

## Jednotlivé zásuvné moduly

Jen velmi málo jednotlivých zásuvných modulů je zde zdokumentováno. Jsou popsány podle typu na stránce nápovědy každého zásuvného modulu.

*Přeložil openai.com*