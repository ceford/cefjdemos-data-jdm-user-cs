<!--
{
    "source": "https://docs.joomla.org/jdocmanual?manual=user&heading=news&filename=news-display.md",
    "title": "Zobrazen\u00ed novinek",
    "description": " ",
    "author": ""
}
-->

## Modul zobrazení zdroje

K dispozici je základní modul *Zobrazení zdroje*, který umožňuje zobrazovat novinky z jiných
webů. Následující snímek obrazovky zobrazuje formulář pro zadání dat s URL
zdroje novinek Joomla Announcements. Všimněte si, že počet slov je nastaven na 100.
Jinak může být délka oznámení pro modul v postranním panelu příliš velká.

![Zadání dat modulu zobrazení zdroje](../../../cs/images/news-feeds/news-display/01-news-joomla-news-form.png)

Výsledek může být nevzhledný, ale lze jej vylepšit pomocí vlastních stylů v souboru user.css:

![Zadání dat modulu zobrazení zdroje](../../../cs/images/news-feeds/news-display/02-news-joomla-news-display.png)

## Stránky zobrazení zdrojů

Jako alternativu k zobrazení novinek v modulu můžete vytvořit položku nabídky,
která zobrazí zdroj novinek na webové stránce. V nabídce administrace:

* Vyberte **Komponenty / Zdroje novinek / Zdroje**. Nejprve můžete vytvořit kategorii
  pro novinky.
* Vyberte tlačítko **Nový** na *panelu nástrojů*.
* Vyplňte formulář **Zdroje novinek: Upravit**:
    - **Odkaz** je odkaz RSS zkopírovaný ze vzdáleného zdroje.
    - **Popis** je volitelný.
    - Karta **Možnosti** obsahuje položky pro nastavení *zobrazení* zdroje.
* **Uložit a zavřít**

![Zadání dat komponenty Zdroje novinek](../../../cs/images/news-feeds/news-display/03-news-feed-data-entry.png)

Vytvořte položku nabídky z nabídky administrace:

* Vyberte **Nabídky / Hlavní nabídka** nebo jinou nabídku pro tuto položku.
* Na *panelu nástrojů Nabídky: Položky* vyberte **Nový**.
* V části **Typ položky nabídky** použijte tlačítko **Vybrat**, vyhledejte a vyberte
*Zdroje novinek / Jeden zdroj novinek*.
* Vyplňte zbytek formuláře podle potřeby.
* **Uložit a zavřít**

![Zadání dat položky nabídky Zdroje novinek](../../../cs/images/news-feeds/news-display/04-news-feed-menu-form.png)

Otestujte ji: přejděte do nabídky webu a vyberte položku nabídky zdroje.

![Zobrazení zdroje novinek](../../../en/images/news-feeds/news-display/05-news-feed-display.png)

Každá položka ve zdroji je element `<li>` uvnitř značky `<ul>`, takže se ve výchozím nastavení
zobrazuje s odrážkou. U dlouhých položek to nemusí být příliš patrné. Můžete použít
vlastní styly v souboru *user.css*. Následující kód umístí každou položku do samostatného rámečku:

```
ul.com-newsfeeds-newsfeed__items {
  list-style-type: none;
  padding-left: 0;
}

ul.com-newsfeeds-newsfeed__items > li {
  padding: 1rem;
  margin-bottom: 1rem;
  border: 2px solid navy;
}
```

Výsledek vypadá takto:

![Vlastní zobrazení zdroje novinek](../../../cs/images/news-feeds/news-display/06-news-feed-custom-display.png)

## Výpis zdrojů novinek v kategorii

Stránka *RSS zdroje novinek Joomla!* obsahuje osm samostatných zdrojů novinek. Můžete
vytvořit zdroj pro některé nebo všechny z nich a přiřadit je ke kategorii, například *Novinky
Joomla*. Poté můžete vytvořit položku nabídky s nastaveným *Typem položky nabídky* na *Výpis zdrojů
novinek v kategorii* a kategorií nastavenou na *Novinky Joomla*.

![Formulář nabídky zdroje novinek podle kategorie](../../../cs/images/news-feeds/news-display/07-news-feed-menu-category-form.png)

Vyzkoušejte to a podívejte se na výsledek!
*Přeloženo serverem openai.com*