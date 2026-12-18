<!--
{
    "source": "https://docs.joomla.org/Moving_the_site_among_directories",
    "title": "P\u0159esunut\u00ed instala\u010dn\u00edho adres\u00e1\u0159e",
    "description": " ",
    "author": ""
}
-->

Joomlu často nainstalujete do podadresáře a poté ji chcete přesunout
do adresáře o úroveň výše. Zde je stručný návod, jak to provést.

Řekněme, že jste Joomlu nainstalovali do následující složky:
public_html/tryjoomla. Nyní, když jste se stránkou spokojeni, ji budete
chtít přesunout do public_html.

1. Přesuňte všechny soubory z podadresáře (tj.
    public_html/tryjoomla) do adresáře o úroveň výše (tj. public_html).
    Můžete použít svého oblíbeného FTP klienta nebo ovládací panel, který
    poskytuje váš hosting.
2. Stáhněte a otevřete soubor configuration.php v textovém editoru.
3. Jednoduše odstraňte název složky tryjoomla z cesty. Vyhledejte
    následující řádky
    ```
    var $live_site = '';
    var $log_path = '/home/username/public_html/tryjoomla/administrator/logs';
    var $tmp_path = '/home/username/public_html/tryjoomla/tmp';
    var $ftp_root = 'public_html/tryjoomla';
    ```

    Změňte na:
    ```
    var $live_site = '';
    var $log_path = '/home/username/public_html/administrator/logs';
    var $tmp_path = '/home/username/public_html/tmp';
    var $ftp_root = 'public_html';
    ```

    Poznámka: Proměnná \$live_site obvykle nemusí mít přiřazenou hodnotu. Pokud
    jí však byla při instalaci hodnota přiřazena, upravte také tuto cestu.
    ```
    var $live_site = 'http://www.example.com/tryjoomla';
    ```

    Změňte na:
    ```
    var $live_site = 'http://www.example.com';
    ```

4. Zkontrolujte soubor .htaccess své stránky. Také v něm by měl být
    podadresář odstraněn. Direktiva RewriteBase by měla být zakomentována.
    Vyhledejte RewriteRule, která obsahuje starý podadresář.
5. Ověřte, že v ovládacím panelu hostingu nejsou nastavená žádná
    přesměrování do starého podadresáře.
6. Pokud máte povolenou mezipaměť, přihlaste se do administrace (která
    nyní bude na adrese `http://www.example.com/administrator`, nikoli
    `http://www.example.com/tryjoomla/administrator`). Přejděte do
    System / Cache a odstraňte všechny soubory mezipaměti.

*Přeložil openai.com*