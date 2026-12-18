<!--
{
    "source": "https://docs.joomla.org/Adding_www_to_a_url",
    "title": "P\u0159id\u00e1n\u00ed www k URL",
    "description": " ",
    "author": ""
}
-->

## Regulární výrazy Apache .htaccess

Pro jednoduché řešení přidejte do souboru `.htaccess` následující:

```bash
    RewriteEngine On
    RewriteCond %{HTTP_HOST} !^(www\.example\.com)?$ [NC]
    RewriteRule (.*) https://www.example.com/$1 [R=301,L]
```

V tomto případě bude URL ve tvaru `https://example.com/index.php?item=1`
přesměrována na `https://www.example.com/index.php?item=1`.

Ve výše uvedeném příkladu:

* `RewriteCond` definuje testovací podmínku.
* `%{HTTP_HOST}` používá proměnnou hostitele z požadavku (example.com).
* `!` znamená NE a `^` znamená ZAČÁTEK – tedy nezačíná na www.example.com
* `(` a `)` zachycují vše mezi závorkami pro použití při zpětném odkazování.
* `\` mění následující znak z řídicího znaku na skutečný znak
* `.` obvykle znamená libovolný znak, ale pokud mu předchází \, znamená tečku.
* `?` činí shodu volitelnou
* `$` znamená KONEC (volitelné shody).
* `[NC]` znamená No Case, tedy bez rozlišení velkých a malých písmen.
* `RewriteRule` je platné, pokud URL nezačíná na www.
* `(.*)` je vzor, v tomto případě jeden znak opakovaný 0krát nebo vícekrát,
    což znamená část URL s cestou. Je zachycen jako $1.
* `https://www.example.com/` je náhrada za část URL s hostitelem.
* `$1` je zachycená cesta.
* `[]` obsahuje příznaky – pokyny, co provést.
* `R=301` je pokyn k odeslání hlavičky Moved Permanently.
* `L` znamená Last v sadě – jakmile byla nalezena shoda, ignorují se všechna následující pravidla.

Úplnější řešení, které současně opravuje několik dalších problémů s
kanonizací:

    RewriteEngine On
    #
    RewriteCond %{THE_REQUEST} ^[A-Z]{3,9}\ /([^/]+/)*index\.html?\ HTTP/
    RewriteRule ^(([^/]+/)*)index\.html?$ http://www.example.com/$1 [R=301,L]
    #
    RewriteCond %{THE_REQUEST} !^POST
    RewriteCond %{THE_REQUEST} ^[A-Z]{3,9}\ /([^/]+/)*index\.php\ HTTP/
    RewriteCond %{SERVER_PORT}>s ^(443>(s)|[0-9]+>s)$
    RewriteRule ^(([^/]+/)*)index\.php$ http%2://www.example.com/$1 [R=301,L]
    #
    RewriteCond %{HTTP_HOST} !^(www\.example\.com)?$
    RewriteRule (.*) http://www.example.com/$1 [R=301,L]

Pokud chcete porozumět tomu, co toto všechno znamená, můžete si přečíst
tyto články:

* [Úvod do Apache mod_rewrite](https://httpd.apache.org/docs/2.4/rewrite/intro.html)
* [Úvod do přesměrování .htaccess](https://www.danielmorell.com/guides/htaccess-seo/redirects/introduction-to-redirects)

*Přeložil openai.com*