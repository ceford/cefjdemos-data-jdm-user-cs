<!--
{
    "source": "https://docs.joomla.org/How_do_you_block_direct_hot_linking_to_image_files_using_htaccess%3F",
    "title": "Zamezen\u00ed hotlinkov\u00e1n\u00ed obr\u00e1zk\u016f",
    "description": " ",
    "author": ""
}
-->

## Definice

Hotlinkování je postup, při kterém je obrázek na jednom webu odkazován z článku
na jiném webu. Může jít o velmi užitečný postup. Tento web používá mnoho
obrázků, které se ve skutečnosti nacházejí na webu docs.joomla.org. Šetří to
čas a úsilí potřebné k vytváření snímků obrazovky a také šířku pásma
tohoto webu. Mohou však nastat problémy s autorskými právy a možná budete chtít
zabránit používání svých obrázků tímto způsobem.

Zde popsaná metoda používá soubor *.htaccess*, což je funkce serveru Apache.
Jiné webové servery mohou poskytovat jiné metody, jak hotlinkování zabránit.

## Pokyny

Umístěte následující kód do souboru *.htaccess* v kořenovém adresáři.
```
<IfModule mod_rewrite.c>
    RewriteEngine on
    RewriteCond %{HTTP_REFERER} !^$
    RewriteCond %{HTTP_REFERER} !^http(s)?://(www\.)?yourdomain.com [NC]
    RewriteCond %{HTTP_REFERER} !^http(s)?://(www\.)?google.com [NC]
    RewriteRule \.(jpg|jpeg|png|gif|webp|svg)$ - [NC,F,L]
</IfModule>
```

### Vysvětlení

* První RewriteCond povoluje přímé požadavky pomocí URL – bez refereru.
* Druhý RewriteCond povoluje požadavky z vaší vlastní domény. Příznak *\[NC\]*
    znamená *No Case*, tedy porovnání znaků s velkými i malými písmeny.
* Třetí RewriteCond povoluje požadavky z Googlu, takže se vaše obrázky
    stále mohou zobrazovat ve výsledcích vyhledávání. Podobné řádky můžete
    přidat pro libovolné další weby, kterým chcete přístup povolit.
* RewriteRule blokuje požadavky na soubory obrázků ze všech domén, které
    nebyly dříve povoleny. Příznak F informuje prohlížeč, aby vrátil hlavičku
    Forbidden (403). L znamená poslední pravidlo.

### Blokování hotlinkování z konkrétních domén

Chcete-li zastavit hotlinkování pouze z konkrétních domén, například *myspace.com*,
*blogspot.com* a *livejournal.com*, a přitom povolit ostatním webům
hotlinkování vašich obrázků, použijte následující kód:

```
<IfModule mod_rewrite.c>
    RewriteEngine On
    RewriteCond %{HTTP_REFERER} ^http(s)?://(.+\.)?myspace\.com/ [NC,OR]
    RewriteCond %{HTTP_REFERER} ^http(s)?://(.+\.)?blogspot\.com/ [NC,OR]
    RewriteCond %{HTTP_REFERER} ^http(s)?://(.+\.)?livejournal\.com/ [NC]
    RewriteRule \.(jpg|jpeg|png|gif|webp|svg)$ - [NC,F,L]
</IfModule>
```

Můžete přidat libovolné množství různých domén. Každý řádek *RewriteCond*
kromě posledního by měl končit příznaky *\[NC,OR\]*. *NC*
znamená ignorování velikosti písmen. *OR* znamená „Or Next“, tedy porovnání tohoto řádku
**nebo** následujícího řádku. U posledního *RewriteCond* se příznak *OR*
vynechává, aby se po posledním *RewriteCond* porovnávání ukončilo.

*Přeložil openai.com*