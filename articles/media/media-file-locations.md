<!--
{
    "source": "https://docs.joomla.org/J6.x:Media_File_Locations",
    "title": "Um\u00edst\u011bn\u00ed medi\u00e1ln\u00edch soubor\u016f",
    "description": " ",
    "author": ""
}
-->

## Úvod

Ve výchozím nastavení Joomla ukládá obrázky uživatelů i dokumentové soubory do složky */images*
instalace Joomla. Veškeré odkazy na tato média Joomla přímo nezpracovává. Webový server je
odesílá, když o ně prohlížeč požádá.

Pokud máte mnoho dokumentů, možná je budete chtít uchovávat v samostatné složce,
nejzřejměji ve složce */files*, která se také nachází v kořenu webu Joomla.

Chcete-li nastavit umístění souborů oddělené od obrázků, nejprve vytvořte
novou složku v kořenu instalace, například **files**.
Pamatujte, že bude součástí odkazu URL, proto používejte malá písmena a žádné mezery ani
interpunkční znaménka.

### FileSystem - Local Plugin

V seznamu pluginů najděte plugin *FileSystem - Local* a otevřete jej. Přidejte
nově vytvořenou složku *files* do seznamu míst, kam můžete ukládat média.
Stačí kliknout na tlačítko + a ze seznamu dostupných
složek vybrat **files**.

![Plugin systému souborů](../../../cs/images/media/media-file-locations/01-plugin-group-file-system-local.png)

Možnost **Vytvářet náhledy** nastavená na **Ano** způsobí vytvoření malých obrázků
s maximální výškou nebo šířkou 200 pixelů ve složce media/cache/com_media/thumbs
se stejnou strukturou složek jako složka médií. To by mělo výrazně zvýšit rychlost
zobrazení složky s mnoha obrázky. U souborů to není potřeba,
protože jsou reprezentovány ikonami.

Ujistěte se, že je plugin povolený. **Uložit a zavřít**.

*Přeložil openai.com*