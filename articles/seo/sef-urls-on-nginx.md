<!--
{
    "source": "https://docs.joomla.org/Enabling_Search_Engine_Friendly_(SEF)_URLs_on_Nginx",
    "title": "SEF URL na Nginx",
    "description": " ",
    "author": ""
}
-->

## Úvod

URL optimalizované pro vyhledávače (SEF), čitelné pro lidi neboli čisté URL jsou URL, která dávají smysl lidem i vyhledávačům, protože vysvětlují cestu ke konkrétní stránce, na kterou odkazují. Joomla! dokáže vytvářet a analyzovat URL v libovolném formátu včetně SEF URL. Nezávisí to na přepisování URL prováděném webovým serverem, takže to funguje, i když Joomla! běží na serveru jiném než Apache s modulem mod_rewrite. SEF URL se řídí určitým pevným vzorem, ale uživatel může pro každý segment URL definovat krátký popisný text (alias).

Interně se místní část SEF URL (část za názvem domény) nazývá trasa. Vytváření a zpracování SEF URL se proto označuje jako směrování a příslušný kód se nazývá směrovač.

Tento článek se zabývá SEF URL v oblíbeném webovém serveru Nginx s otevřeným zdrojovým kódem.

## Kroky pro servery NginX¶

- Přidejte do konfigurace svého serveru (vhost) v souboru nginx.conf následující kód:

```
    # Support Clean (aka Search Engine Friendly) URLs
    location / {
       try_files $uri $uri/ /index.php?$args;
    }
```

- Pokud výše uvedené nefunguje, přidejte do konfigurace svého serveru v souboru nginx.conf následující kód: (Toto fungovalo s nginx 1.4.6 v Ubuntu.)
```
    server {
      ....
      location / {
      expires 1d;

      # Enable joomla SEF URL's inside Nginx
      try_files $uri $uri/ /index.php?$args;
      }
      ....
    }
```

- Přihlaste se do administrace a otevřete Globální konfiguraci.
- Povolte možnost **URL vhodné pro vyhledávače** a uložte nastavení. Tato možnost převádí URL z nativního formátu Joomla! do formátu SEF. Ověřte, že váš web funguje správně. Vaše URL by nyní měla vypadat takto: `http://www.example.com/index.php/the-­news/1-­latest­-news/1­-welcome­-to­-joomla`. Pokud váš web nefunguje správně, přečtěte si [Proč se váš web po zapnutí SEF (URL vhodných pro vyhledávače) rozhodí?](https://docs.joomla.org/Why_does_your_site_get_messed_up_when_you_turn_on_SEF_(Search_Engine_Friendly_URLs)%3F)
- Povolte možnost **Použít Apache mod_rewrite/přepisování URL** a uložte nastavení. Tato možnost používá funkci Apache mod_rewrite k odstranění části *index.php* z URL. Ověřte, že váš web funguje správně. Vaše URL by nyní měla vypadat takto: `http://www.example.com/the-­news/1­-latest-­news/1-­welcome-­to­-joomla`. Pokud tato možnost způsobuje chyby, přečtěte si [Jak zkontrolovat, zda je na vašem serveru povoleno mod rewrite](https://docs.joomla.org/How_to_check_if_mod_rewrite_is_enabled_on_your_server). Pokud není povoleno a máte přístup k souboru `apache/conf/httpd.conf`, otevřete tento soubor a ověřte, že řádek `LoadModule rewrite_module modules/mod_rewrite.so` není zakomentován. V případě potřeby řádek odkomentujte a restartujte webový server Apache. Pokud nelze *mod_rewrite* povolit, ponechte tuto možnost vypnutou. Nezáleží na tom, zda ponecháte soubor `.htaccess` přejmenovaný.
- *Pokud se domníváte, že je to nutné*, povolte možnost **Přidat příponu k URL** a *uložte nastavení*. Tato možnost přidá na konec URL příponu `.html`. Na to, zda je to nutné nebo dokonce užitečné, existují různé názory. Zdá se, že vyhledávačům nezáleží na tom, zda URL končí příponou `.html`, nebo ne.
- Otevřete Správce pluginů a povolte plugin **Systém – SEF**. Tento plugin přidává podporu SEF k odkazům ve vašich článcích Joomla. Pracuje přímo s HTML a nevyžaduje speciální značku.

*Přeložil openai.com*