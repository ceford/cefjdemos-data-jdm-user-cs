<!--
{
    "source": "https://docs.joomla.org/J4.x:Template_Layouts",
    "title": "Rozvr\u017een\u00ed \u0161ablon",
    "description": " ",
    "author": ""
}
-->

## Struktury souborů rozvržení

V **šabloně** každé rozšíření, které generuje výstup HTML, umisťuje kód
výstupu do souboru šablony v rámci struktury souborů rozšíření, často ve
složce s názvem tmpl. Několik příkladů:

- /modules/mod_login/tmpl/default.php
- /modules/mod_login/tmpl/default_logout.php
- /components/com_content/tmpl/article/default.php
- /plugins/content/vote/tmpl/vote.php

V **přepsání šablony** se v rámci struktury souborů šablony vytvoří soubor
se stejným názvem a ten se použije namísto souboru ve struktuře souborů
rozšíření. Odpovídající příklady:

- /templates/cassiopeia/html/mod_login/default.php
- /templates/cassiopeia/html/mod_login/default_logout.php
- /templates/cassiopeia/html/com_content/article/default.php
- /templates/cassiopeia/html/plg_content_vote/vote.php

To vám umožňuje přizpůsobit výstup podle vašich potřeb. Nemáte však možnost
zvolit, zda své přepsání použijete, či nikoli. Vždy se použije.

V **alternativním rozvržení šablony** vytvoříte soubor s jiným názvem, než
má originál, ale ve stejné složce šablony. Nový název nesmí obsahovat znak
podtržítka. Vytvoříte také každý soubor, který sdílí první část původního
názvu. Příklad:

- /templates/cassiopeia/html/mod_login/expires.php
- /templates/cassiopeia/html/mod_login/expires_logout.php

Poté je možné zvolit, zda použít původní výchozí rozvržení, nebo alternativní
rozvržení. Volba se provádí ve formuláři pro úpravu modulu nebo komponenty
(karta Pokročilé pro moduly, karta Možnosti pro články). Upozorňujeme, že ne
všechna rozšíření umožňují přepsání nebo alternativní rozvržení.

**Pozor:** pluginy neposkytují mechanismus pro výběr alternativních
rozvržení.

## Alternativní rozvržení modulů

Vytvoření alternativního rozvržení modulu je podobné vytvoření přepsání
šablony modulu. V obou případech vytvoříte složku
`templates/.../html/`. Například složka pro přepsání šablony nebo alternativní
rozvržení modulu „mod_login“ pro šablonu cassiopeia by byla
`templates/cassiopeia/html/mod_login/`.

Mezi přepsáním šablony a alternativním rozvržením jsou dva důležité rozdíly.
Prvním je název souboru. Pro přepsání šablony byste soubor pojmenovali
`default.php`, aby odpovídal názvu souboru v jádru. Pro alternativní rozvržení
použijete jiný název. Jediné pravidlo je, že **název souboru nesmí obsahovat
žádné podtržítko**.

Druhým důležitým rozdílem je, že na rozdíl od souborů přepsání šablony,
které se použijí automaticky při každém zobrazení modulu pomocí šablony
s přepsáním, se soubor alternativního rozvržení použije pouze tehdy, když
jej vyberete jako parametr v nastavení parametrů modulu.

### Praktický příklad – mod_login

- Přejděte do **Systém **→** Šablony webu **→** Podrobnosti a soubory šablony Cassiopeia**
- Vyberte kartu **Vytvořit přepsání**.
- V seznamu modulů vyberte položku **mod_login**.
- Na kartě Editor vyberte **html **→** mod_login**, abyste zobrazili nově
  vytvořené kopie šablon výstupu mod_login.
- Přejmenujte **default.php** na jiný název bez podtržítka, v tomto příkladu
  **expires.php**.
- Přejmenujte **default_logout.php** na **expires_logout.php**.

Nyní máte dva soubory s přesně stejným obsahem jako originály.
Změňte obsah souboru expires_logout.php a přidejte zprávu informující
uživatele, v kolik hodin po každém načtení stránky relace vyprší.

Na řádek 16 ihned pod existující příkazy use přidejte následující:

    use Joomla\CMS\Factory;

    date_default_timezone_set('Europe/London');
    $config = Factory::getContainer()->get('config');
    $lifetime = $config->get('lifetime', 0);
    $time = time() + $lifetime * 60;
    $endTime = date('H:i:s', $time); // time() returns a time in seconds already

A na řádek 36 ihned za řádek obsahující příkaz endif přidejte tento kód:

```html
<p class="text-center">
Your session will expire at <br><?php echo $endTime; ?>
</p>
```

Zavřete soubory Cassiopeia. Vyberte **Obsah **→** Moduly webu** a
otevřete modul Přihlášení. Na kartě Pokročilé v položce Rozvržení najdete,
že máte na výběr mezi možnostmi **-- Z modulu -- / Výchozí** a
**-- Ze šablony cassiopeia -- / expires**.

![modul přihlášení zobrazující alternativní rozvržení](../../../en/images/templates/template-layouts/01-layouts-module-login.png)

Jedním ze způsobů, jak můžete tuto funkci využít, je mít dva přihlašovací
formuláře, jeden s veřejným přístupem a druhý s přístupem pro superuživatele.
U druhého vyberte možnost **expires** a pouze superuživatelé uvidí upozornění
na čas vypršení relace.

Je důležité si uvědomit, že pokud je v obrazovce parametrů modulu zadán
alternativní soubor rozvržení pro modul, použije se tento soubor pro daný
modul bez ohledu na to, jaká šablona se použije k zobrazení stránky, na které
je modul zobrazen. Správce proto odpovídá za to, že soubor rozvržení bude
fungovat požadovaným způsobem v každé šabloně, ve které může být tento modul
zobrazen.

### Překlad

Název souboru můžete přeložit pomocí přepsání jazyka. Zkuste
následující postup:

- Vyberte **Systém **→** Panel správy **→** Přepsání jazyka**
- Vyberte svůj jazyk a umístění Administrátor.
- Vyberte tlačítko **Nový** a vyplňte formulář. V tomto příkladu je
  klíčem jazyka **TPL_CASSIOPEIA_MOD_LOGIN_LAYOUT_EXPIRES** a
  text může být **Přihlášení / Odhlášení s časem vypršení platnosti**
- Uložte a zavřete formulář a vraťte se do formuláře modulu Přihlášení.

![formulář pro úpravu přepsání jazyka](../../../en/images/templates/template-layouts/02-layouts-language-override-form.png)

Pole formuláře pro výběr rozvržení modulu s přeloženým výrazem
**expires**:

![výběr alternativních rozvržení modulu](../../../en/images/templates/template-layouts/03-layouts-example-translated.png)

## Alternativní rozvržení komponent

Alternativní rozvržení komponent fungují podobně jako rozvržení modulů.
Soubor se umístí do stejné složky, do které byste umístili soubor s
přepsáním šablony. Chcete-li například vytvořit alternativní rozvržení
článku pro šablonu „cassiopeia“, umístili byste soubor do složky
`templates/cassiopeia/html/com_content/article/`. Stejně jako u rozvržení
modulů nesmí mít soubor stejný název jako soubor jádra a nesmí v názvu
obsahovat podtržítka. V této složce také nesmí být soubor XML se stejným
názvem. (Soubory XML probereme níže v části Alternativní rozvržení
položek nabídky.)

Globální hodnotu pro rozvržení komponent můžete nastavit v okně Možnosti
komponenty. Například v okně Článek: Možnosti se nachází parametr
*Vybrat rozvržení*, jak je znázorněno níže:

![formulář možností článků se seznamem alternativních rozvržení](../../../en/images/templates/template-layouts/04-layouts-articles-options.png)

Stejně jako u rozvržení modulů se rozvržení komponent zobrazují jako
možnosti parametrů na obrazovce pro úpravu jednotlivé komponenty.
Například u článku se parametr zobrazuje na kartě Články: Upravit
možnosti, jak je znázorněno níže.

![formulář úprav článku zobrazující seznam alternativních rozvržení](../../../en/images/templates/template-layouts/05-layout-article-edit.png)

Stejně jako u ostatních parametrů použije nastavení Použít globální
nastavení hodnotu z parametru Možnosti. Nastavení Z výchozího nastavení
komponenty použije výchozí rozvržení komponenty. Alternativní rozvržení,
která jste vytvořili pro různé šablony, se zobrazují pod nadpisem
příslušné šablony.

Názvy souborů lze přeložit. Níže uvedený řádek:
```ini
    TPL_CASSIOPEIA_COM_CONTENT_ARTICLE_LAYOUT_MYLAYOUT="Title Only No XML"
```

přeloží soubor nazvaný „mylayout.php“ jako „Pouze nadpis bez XML“.

Pro jedno rozvržení můžete mít více než jeden soubor. Počáteční soubor
musí být pojmenován bez podtržítek a všechny další soubory musí
podtržítka obsahovat.

Alternativní rozvržení komponent lze použít u článků, kontaktů nebo
zdrojů zpráv.

Alternativní rozvržení komponent se používají pouze při splnění dvou
podmínek: (1) jsou zadána v parametrech komponenty a (2) pro tuto
konkrétní komponentu neexistuje položka nabídky. Pokud máte například
pro daný článek nastavenou jednu nebo více položek nabídky typu
„Samostatný článek“, alternativní rozvržení tohoto článku se nepoužije.
Místo něj se použije rozvržení určené v položce nabídky. To odpovídá
obecnému způsobu fungování parametrů komponent, kdy specifičtější
nastavení (v tomto případě položka nabídky samostatného článku)
přepíše méně specifické nastavení (v tomto případě parametry článku).

## Alternativní rozvržení kategorií

Alternativní rozvržení kategorií fungují jako rozvržení komponent.
Pravidla pro zadávání souborů rozvržení jsou stejná. Jediný rozdíl je v
tom, že se složka kategorií, nikoli složka komponenty. Alternativní
rozvržení kategorie kontaktů pro šablonu cassiopeia by například patřilo
do složky `templates/cassiopeia/html/com_contact/category`.

Globální rozvržení kategorií můžete nastavit na obrazovce Možnosti každé
komponenty. Níže je příklad z formuláře Kontakty: Možnosti / Kategorie:

![formulář možností komponenty kontaktů zobrazující alternativní rozvržení](../../../en/images/templates/template-layouts/06-layouts-contacts-options.png)

Alternativní rozvržení kategorií se zobrazí při přidávání nebo úpravě
kategorie ve formuláři Komponenta: Upravit kategorii / Možnosti, jak je
znázorněno níže.

![formulář možností komponenty kontaktů zobrazující alternativní rozvržení](../../../en/images/templates/template-layouts/07-layouts-contacts-category-options.png)

Alternativní rozvržení kategorií lze použít pro články, reklamní
bannery, kontakty a zdroje zpráv.

Stejně jako u rozvržení komponent se rozvržení kategorie použije pouze
tehdy, když:

1.  je vybráno v globálních parametrech nebo v parametrech kategorie.
2.  pro danou kategorii neexistuje konkrétní položka nabídky.

Pokud je pro konkrétní kategorii nastavena položka nabídky, použije se
místo alternativního rozvržení kategorie rozvržení vybrané v nabídce.

## Blog a seznam kategorií článků

Pro články jsou k dispozici dvě základní rozvržení kategorií: Blog a
Seznam. Každé z těchto rozvržení se zobrazuje na kartě Kategorie ve
formuláři Články: Možnosti pod nadpisem „Z komponenty“. V seznamu se
zobrazují také alternativní rozvržení, takže jako výchozí rozvržení
kategorie lze globálně nebo při úpravě jedné kategorie článků vybrat
rozvržení Blog, Seznam nebo alternativní rozvržení šablony.

![formulář možností komponenty kontaktů zobrazující alternativní rozvržení](../../../en/images/templates/template-layouts/08-layouts-articles-options-category.png)

To znamená, že stejně jako u jiných možností rozvržení můžete určit,
zda odkazy na kategorie článků používají rozvržení blogu nebo seznamu.
Je důležité si uvědomit, že stejně jako u jiných parametrů rozvržení se
tato možnost projeví pouze tehdy, když pro danou kategorii neexistuje
položka nabídky jedné kategorie.

## Alternativní položky nabídky

Alternativní položky nabídky mají oproti ostatním jednu důležitou
odlišnost. Chcete-li vytvořit alternativní rozvržení položky nabídky,
musíte zahrnout soubor XML, jehož název odpovídá názvu původního souboru
rozvržení. Chcete-li například vytvořit alternativní položku nabídky
s názvem „myarticle“ pro článek v šabloně cassiopeia, vytvořili byste ve
složce `templates/cassiopeia/html/com_content/article` dva soubory
s názvy `myarticle.php` a `myarticle.xml`. Pokud byste chtěli zahrnout
další soubory rozvržení, přidali byste tyto soubory s podtržítky v názvech.

Soubor XML používá stejný formát jako základní soubory XML položek
nabídky. To vám umožňuje nejen vytvořit přizpůsobené rozvržení pro tuto
položku nabídky, ale také vytvořit přizpůsobené parametry. Můžete
například některé parametry skrýt nebo přidat nové parametry.

Alternativní položky nabídky se zobrazí při výběru typu položky nabídky,
jak je znázorněno níže.

![seznam výběru položky nabídky](../../../en/images/templates/template-layouts/09-layouts-menu-blog-menu-creation.png)

Alternativní položky nabídky se používají a fungují stejným způsobem
jako standardní položky nabídky. Protože jsou již založeny na
přizpůsobených rozvrženích, přepsání šablony se na alternativní položky
nabídky nevztahují.

Jak bylo uvedeno výše, rozvržení položek nabídky mají přednost před
alternativními rozvrženími komponent nebo kategorií.

Překlad alternativních položek nabídky se v souborech XML provádí pomocí
následujících značek. Formát je `"TPL_"<template name>_<component>_<view>_<menu item name>_<tag type>`. Například následující řádky přeloží název, možnost a
popis alternativní položky nabídky s názvem „catmenuitem“.
```
    TPL_CASSIOPEIA_COM_CONTENT_CATEGORY_VIEW_CATMENUITEM_TITLE="cassiopeia Custom Category Layout"
    TPL_CASSIOPEIA_COM_CONTENT_CATEGORY_VIEW_CATMENUITEM_OPTION="cassiopeia Custom"
    TPL_CASSIOPEIA_COM_CONTENT_CATEGORY_VIEW_CATMENUITEM_DESC="Description for cassiopeia custom category layout."
```

Tyto řetězce je nutné přidat do souboru
`administrator/language/overrides/en-GB.override.ini`, můžete však použít
formulář Přepsání jazyka popsaný výše.

Soubor catmenuitem.xml by začínal takto:

```xml
<?xml version="1.0" encoding="utf-8"?>
<metadata>
   <layout title="TPL_CASSIOPEIA_COM_CONTENT_CATEGORY_VIEW_CATMENUITEM_TITLE" option="TPL_CASSIOPEIA_COM_CONTENT_CATEGORY_VIEW_CATMENUITEM_OPTION">
      <help
         key = "JHELP_MENUS_MENU_ITEM_ARTICLE_SINGLE_ARTICLE"
      />
      <message>
         <![CDATA[TPL_CASSIOPEIA_COM_CONTENT_CATEGORY_VIEW_CATMENUITEM_DESC]]>
      </message>
   </layout>
```

## Řízení šablony pro alternativní položky nabídky

Jak bylo uvedeno výše, přítomnost souboru XML způsobí, že se
alternativní rozvržení stane položkou nabídky. Formát souboru XML je
stejný jako formát základních souborů XML položek nabídky. Pomocí tohoto
souboru XML můžete přidat parametry, které chcete pro tuto položku nabídky
zahrnout. Mohou být stejné jako u některé ze základních položek nabídky,
případně můžete základní parametry vynechat nebo přidat nové. Upozorňujeme,
že pokud přidáte nové parametry, lze je použít v souboru rozvržení, ale
nebudou použity v základních souborech modelu ani zobrazení.

Je také možné přepsat nastavení parametrů základních parametrů.
Příkladem je řízení toho, se kterými šablonami lze alternativní rozvržení
položky nabídky zobrazit. V některých případech můžete chtít povolit
zobrazení vlastní položky nabídky s libovolnou šablonou webu. V jiných
případech můžete chtít omezit rozvržení této položky nabídky na jednu
konkrétní šablonu. V takové situaci byste do souboru XML položky nabídky
jednoduše přidali následující parametr:

89432005f8db2441e6a6772c6b007a1

Tím se přepíše základní parametr `template_style_id`. Nastavení šablony
na hodnotu „cassiopeia“ v tomto případě omezí uživatele pouze na výběr
stylů šablony pro šablonu „cassiopeia“.

## Další informace

-  Základy
  šablon
-  Složky a soubory šablony Cassiopeia
-  Přizpůsobení šablony
  Cassiopeia
-  Přepsání
  šablon
-  Rozvržení
  šablon
-  Zjednodušená šablona Cassiopeia – případová
  studie –
  jednoduchá šablona založená na šabloně Cassiopeia

*Přeložil openai.com*