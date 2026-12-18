<!--
{
    "source": "https://docs.joomla.org/Enabling_Search_Engine_Friendly_(SEF)_URLs_on_Apache",
    "title": "SEF URL na Apache",
    "description": " ",
    "author": ""
}
-->

## Ověření, že je povolen soubor .htaccess

Zkontrolujte, zda konfigurace Apache umožňuje přepisování pomocí souboru .htaccess. Musíte
se ujistit, že jsou přepisy povoleny, jinak bude soubor .htaccess v kořenovém
adresáři Joomla! ignorován nebo způsobí chybu. V části konfiguračního souboru
virtuálního hostitele nebo v hlavním konfiguračním souboru (`httpd.conf`)
musíte mít něco podobného níže uvedenému příkladu, který povoluje přepisy:

```bash
<Directory "/home/user/public_html">
  AllowOverride All
</Directory>

<Directory "/path/to/htdocs">
  AllowOverride All Options=[an option],[an option],...
</Directory>
```

Existují i jiné způsoby, jak otestovat, zda je soubor `.htaccess` povolen, pokud
nemáte přístup ke konfiguračním souborům svého webu. Další informace naleznete v
[průvodci souborem .htaccess](http://httpd.apache.org/docs/current/howto/htaccess.html)
na webu *The Apache Software Foundation*.

## Postup krok za krokem

Toto jsou pokyny krok za krokem. Dodržujte je v uvedeném pořadí.
Pokud některý krok selže, **nepokračujte, dokud problém nevyřešíte**.

1.  Přejmenujte soubor `htaccess.txt` v základní složce Joomla! na `.htaccess`.
2.  *Tento krok nemusí být nutný.* Otevřete soubor `.htaccess` v textovém editoru.
    Odkomentujte `RewriteBase /` (odstraňte první znak, \#). Pokud je
    Joomla nainstalována ve vlastní složce, zadejte za lomítko název složky Joomla.
    Například `RewriteBase /vasaslozkajo​​omla`.
3.  Přihlaste se do administrace a otevřete Globální konfiguraci.
4.  Povolte možnost **Používat Apache mod_rewrite/přepisování URL** a
    *Uložte*. Tato možnost používá funkci Apache *mod_rewrite* k
    odstranění části „index.php“ z URL.

    Zkontrolujte, zda váš web funguje správně. Vaše URL by nyní měla vypadat takto:

        `http://www.example.com/the-­news/1­-latest-­news/1-­welcome-­to­-joomla`

    Pokud tato možnost způsobuje chyby, přečtěte si
    [Jak zkontrolovat, zda je na serveru povolen mod_rewrite](https://docs.joomla.org/How_to_check_if_mod_rewrite_is_enabled_on_your_server).

    - Pokud není povolen a máte přístup k souboru
      `apache/conf/httpd.conf`, otevřete tento soubor a zkontrolujte, zda není řádek
      `LoadModule rewrite_module modules/mod_rewrite.so` zakomentován.
      V případě potřeby řádek odkomentujte a restartujte webový server Apache.
    - Pokud *mod_rewrite* nelze povolit, ponechte tuto možnost vypnutou. Nevadí,
      pokud soubor `.htaccess` ponecháte přejmenovaný.
5.  *Pokud se domníváte, že je to nutné*, povolte možnost **Přidat příponu k URL**
    a *Uložte*. Tato možnost přidá na konec URL `.html`. Na to, zda je to
    nutné, nebo dokonce užitečné, existují různé názory. Vyhledávačům zřejmě
    nezáleží na tom, zda URL končí příponou `.html`, nebo ne.
6.  Otevřete Správce pluginů a povolte plugin **Systém – SEF**. Tento
    plugin přidává podporu SEF do odkazů ve vašich článcích Joomla. Funguje
    přímo nad HTML a nevyžaduje speciální značku.

*Přeložil openai.com*