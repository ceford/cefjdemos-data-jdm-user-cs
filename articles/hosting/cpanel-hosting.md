<!--
{
    "source": "https://docs.joomla.org/J4.x:Hosting_Setup",
    "title": "Hosting s cPanel",
    "description": " ",
    "author": ""
}
-->

## Úvod

## Hosting s cPanel

Když se přihlásíte ke své hostingové službě cPanel, měli byste
uvidět toto:

![ovládací panel hostingu cPanel](../../../en/images/hosting/cpanel-hosting/01-cpanel-hosting.png)

### Nastavení databáze

Panel Databáze slouží k vytvoření databáze a uživatele databáze pro
Joomlu.

Vyberte položku MySQL Databases a do formuláře zadejte název databáze.
První část formuláře je předdefinovaná. Zbytek je na vás. Název by měl
být krátký a možná ne zcela zřejmý – například *jblog*.

Ve stejném formuláři přejděte dolů do části *Add New User*. Zadejte
uživatelské jméno. Může být libovolné. Bude použito v konfiguračním
souboru Joomly, takže si ho nemusíte pamatovat. Pomocí generátoru hesel
vytvořte heslo, které si nebudete pamatovat, a zkopírujte ho do textového
editoru – budete ho potřebovat během instalace Joomly.

Ve stejném formuláři přejděte dolů do části *Add User to Database*.
Z rozevíracích seznamů vyberte vytvořeného uživatele a vytvořenou databázi
a poté klikněte na tlačítko Add. Otevře se formulář pro správu oprávnění.
Zaškrtněte políčko *All Privileges* a poté klikněte na tlačítko *Make
Changes*.

To je vše – nyní máte databázi připravenou pro instalaci Joomly.

### Nahrání zdrojového kódu Joomly

V určité fázi jste si stáhli soubor zip se zdrojovým kódem Joomly
do svého notebooku nebo stolního počítače. Nyní se musíte rozhodnout, jak
strukturovat svůj web. Kořenovým adresářem vašeho webu je složka
*public_html*. Mohli byste do ní umístit Joomlu. To vám však znemožní
používat na stejném webu jinou aplikaci. Mohli byste mít například dvě
zcela oddělené instalace Joomly, jednu pro produkční provoz (veřejné
zobrazení) a druhou pro testování (soukromé zobrazení). Mohli byste tedy
vytvořit složku v adresáři *public_html*, pojmenovat ji například *j4*,
a nahrát do ní Joomlu. Mohli byste mít další složku s názvem *j4test*
a umístit do ní další kopii Joomly. Níže uvedený obrázek znázorňuje
takové uspořádání se dvěma weby Joomla.

![správce souborů hostingu cPanel](../../../en/images/hosting/cpanel-hosting/02-cpanel-file-manager.png)

Jakmile se rozhodnete pro strukturu, vyberte ve Správci souborů zvolenou
složku Joomly a klikněte na tlačítko Upload. Ve formuláři pro nahrávání
vyberte v místním počítači soubor zip se zdrojovým kódem Joomly a nahrajte
ho do vybrané složky. Po nahrání se vraťte do Správce souborů, vyberte
soubor *zip* a klikněte na tlačítko Extract. Po rozbalení můžete soubor
*zip* vybrat a odstranit.

To je vše! Jste připraveni nainstalovat Joomlu.

*Přeložil openai.com*

