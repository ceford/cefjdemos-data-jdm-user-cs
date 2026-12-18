<!--
{
    "source": "https://docs.joomla.org/J4.x:Media:_Options",
    "title": "M\u00e9dia: Mo\u017enosti",
    "description": " ",
    "author": ""
}
-->

## Úvod

Stránka *Média: Možnosti* slouží ke správě nahrávání a ukládání médií,
obrázků i souborů. **Pozor:** některé typy souborů mohou mít bezpečnostní
důsledky – mohou představovat způsob, jak se hacker dostane dovnitř.

Formulář *Média: Možnosti* otevřete výběrem tlačítka **Možnosti** na
panelu nástrojů na stránce Média. Pole jsou opatřena podrobnými komentáři a
výchozími hodnotami, které by měly vyhovovat téměř všem webům. Formulář
možností obvykle potřebujete použít pouze v případě, že chcete uchovávat
soubory odděleně od obrázků nebo máte neobvyklý formát souboru, který není
uveden ve výchozím seznamu.

## Snímek obrazovky

![Formulář možností médií](../../../cs/images/media/media-options/01-media-options.png)

## Cesta k souborům a složkám

V konfiguračním formuláři jde o samostatné položky, obě však v nové instalaci
Joomly odkazují na složku *images*. Pokud chcete ukládat média, která nejsou
obrázky (například soubory PDF, tabulky a textové soubory), postupujte takto:

1. V kořenové složce instalace Joomly vytvořte složku s názvem *files*.
2. Povolte zásuvný modul * FileSystem - Local* a nakonfigurujte jej podle popisu
   v článku [Umístění mediálních souborů](jdocmanual?article=user/media/media-file-locations).
3. Do pole *Cesta ke složce se soubory* ve formuláři Možnosti médií zadejte
   název složky *files*.

Do formuláře Možnosti zadejte název složky do pole **Cesta ke složce se
soubory**. Ujistěte se, že nepoužíváte název existující základní složky
Joomly.

Po nastavení budete moci v místní části zobrazení Média vybírat mezi složkami
obrázků a souborů.

![Stránka médií](../../../cs/images/media/media-options/02-media-sample-data-cassiopeia.png)

## Další typy obrázků nebo dokumentů

Může se stát, že obrázek nebo dokument nelze nahrát. V takovém případě
zkontrolujte, zda se jeho přípona nachází mezi *Povolenými příponami*, zda
patří mezi *Povolené typy přípon* pro média a zda je uvedena mezi
*Povolenými typy MIME* (možná si to budete muset vyhledat). Všechny tři
hodnoty musí být správné, jinak bude nahrávání odmítnuto.
*Přeloženo webem openai.com*