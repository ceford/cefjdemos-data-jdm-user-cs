<!--
{
    "source": "https://docs.joomla.org/How_do_you_block_directory_scans_using_htaccess%3F",
    "title": "Zak\u00e1z\u00e1n\u00ed v\u00fdpisu adres\u00e1\u0159\u016f",
    "description": " ",
    "author": ""
}
-->

## Kontext

Ve výchozím nastavení webový server Apache zobrazí seznam všech souborů a
podadresářů v adresáři, který neobsahuje konfiguračním nastavením definovaný
indexový soubor (index.html nebo index.php). To může být užitečné na osobním
testovacím serveru, ale na produkčním serveru představuje závažné bezpečnostní
riziko.

V minulosti bylo běžnou praxí zahrnout prázdný soubor index.html do všech
adresářů Joomla, aby se tomuto problému zabránilo na nesprávně
nakonfigurovaných serverech. To už dnes neplatí. Očekává se správná konfigurace
serveru, ať už v konfiguračních souborech serveru, nebo v jednotlivých souborech
.htaccess. První možnost je upřednostňována, protože se použije na všechny
weby na serveru.

Weby v prostředí sdíleného hostingu však mohou očekávat, že každý web upraví
konfiguraci serveru pomocí souborů .htaccess. Server musí být nastaven na
„AllowOverride Options“ nebo „AllowOverride All“, aby bylo možné přepsání
nastavení v souboru .htaccess.

## Použití souboru .htaccess

Soubor htaccess.txt dodávaný s Joomlou lze na serverech Apache použít tak, že
jej přejmenujete nebo zkopírujete na .htaccess. Obsahuje mnoho nastavení
sloužících k ochraně webů Joomla před útoky hackerů. Mimo jiné v něm naleznete
následující nastavení zabraňující výpisu adresářů:

```
Options -Indexes

## No directory listings
<IfModule mod_autoindex.c>
    IndexIgnore *
</IfModule>
```

## Otestujte svůj web

Jedním ze způsobů, jak otestovat svůj web, je zadat URL adresu složky s obrázky
do adresního řádku prohlížeče: `https://yourdomain.com/images/`. Protože složka
s obrázky obvykle neobsahuje soubor index.html ani index.php, měli byste vidět
zcela prázdnou stránku. Pokud se zobrazí seznam všech souborů a složek, pak
nezabraňujete procházení adresářů v žádné části svého webu. Opravte to!

*Přeložil openai.com*