<!--
{
    "source": "https://docs.joomla.org/J4.x:Cassiopeia_templateDetails.xml",
    "title": "Cassiopeia templateDetails.xml",
    "description": " ",
    "author": ""
}
-->

## Umístění a účel

Příklad souboru `templateDetails.xml` si můžete prohlédnout v části
**Systém → Šablony webu → Podrobnosti a soubory Cassiopeia**. Můžete
jej tam také upravit, pokud k tomu máte dobrý důvod. Jinak jej nechte
být! Každá šablona takový soubor obsahuje a dědičná šablona zpočátku
sestává ze struktury souborů obsahující pouze tento jeden soubor.

Soubor `templateDetails.xml` obsahuje data, která Joomla! potřebuje ke
správě a zobrazení šablony. Patří sem metadata používaná k poskytování
informací o šabloně, umístění složek a souborů, pozice modulů šablony a
uživatelsky volitelné možnosti konfigurace. Obsah souboru
templateDetails.xml se bude u jednotlivých šablon lišit.

## Cassiopeia templateDetails.xml

Soubory ve formátu XML mají přesně definovanou strukturu. Soubor XML musí
mít správnou syntaxi, jinak nebude fungovat!

### Formát XML

První řádek každého souboru `templateDetails.xml` musí začínat definicí
DOCTYPE XML.

Následující řádek informuje Joomla!, že data v tomto souboru jsou určena
pro rozšíření šablony webu. Všechna data šablony jsou obsažena mezi
počátečními a koncovými značkami.

```xml
<extension type="template" client="site">
...
</extension>
```

### Metadata

První část dat šablony obvykle definuje informace o šabloně, například:
názvy, data, kontaktní informace, autorská práva, číslo verze a popis.

```xml
<extension version="3.1" type="template" client="site">
    <name>cassiopeia</name>
    <version>1.0</version>
    <creationDate>2017-02</creationDate>
    <author>Joomla! Project</author>
    <authorEmail>admin@joomla.org</authorEmail>
    <copyright>(C) 2017 Open Source Matters, Inc.</copyright>
    <description>TPL_CASSIOPEIA_XML_DESCRIPTION</description>
    <inheritable>1</inheritable>
```

Všimněte si, že šablona, která může mít dědičné šablony, má hodnotu
ineritable nastavenu na 1. Dědičné šablony mají tuto hodnotu nastavenu na
0. Tato data se používají v seznamu Šablony: Šablony (web), jak je
znázorněno níže.

![seznam šablon webu](../../../en/images/templates/cassiopeia-templatedetails-xml/01-templates-list.png)

Popis obsahuje jazykový klíč, nikoli skutečný textový řetězec popisu.
Klíč je za běhu nahrazen textem získaným z jazykového souboru. Jazykové
soubory jsou definovány v jazykové části souboru `templateDetails.xml`.

![formulář úprav stylu šablon](../../../en/images/templates/cassiopeia-templatedetails-xml/02-templates-edit-style.png)

### Složky a soubory

Složky a soubory šablony Cassiopeia jsou uloženy na dvou oddělených
místech. Soubory PHP a související soubory jsou uloženy ve složce
site/templates. Mediální soubory (css, obrázky, js a scss) jsou uloženy
ve složce site/media. Tato umístění jsou v souboru XML definována
následovně:

```xml
    <files>
        <filename>component.php</filename>
        <filename>error.php</filename>
        <filename>index.php</filename>
        <filename>joomla.asset.json</filename>
        <filename>offline.php</filename>
        <filename>templateDetails.xml</filename>
        <folder>html</folder>
    </files>
    <media destination="templates/site/cassiopeia" folder="media">
        <folder>js</folder>
        <folder>css</folder>
        <folder>scss</folder>
        <folder>images</folder>
    </media>
```

Toto je vzor používaný ve všech moderních šablonách Joomla 4 a 5. Strukturu
lze zobrazit ve formuláři Šablony: Přizpůsobit (Cassiopeia):

![stránka přizpůsobení šablony Cassiopeia](../../../en/images/templates/cassiopeia-templatedetails-xml/03-templates-customise-cassiopeia.png)

### Pozice modulů

Dostupné pozice modulů jsou definovány následovně:

```xml
    <positions>
        <position>topbar</position>
        <position>below-top</position>
        <position>menu</position>
        <position>search</position>
        <position>banner</position>
        <position>top-a</position>
        <position>top-b</position>
        <position>main-top</position>
        <position>main-bottom</position>
        <position>breadcrumbs</position>
        <position>sidebar-left</position>
        <position>sidebar-right</position>
        <position>bottom-a</position>
        <position>bottom-b</position>
        <position>footer</position>
        <position>debug</position>
    </positions>
```

Každá značka vytvoří pozici modulu, která je dostupná v seznamu pozic
ve formuláři úprav modulu. Jednoduchý formát seznamu pozic znamená, že jej
lze snadno přizpůsobit. Chcete-li například přidat novou pozici modulu
do seznamu **v dědičné šabloně**, jednoduše přidejte novou značku dovnitř
značky s jedinečným názvem používajícím pouze malá písmena bez mezer.
Mějte na paměti, že tím přidáte pozici pouze do formulářů úprav modulů;
k vykreslení nové pozice na straně webu je nutný další vývoj v jiných
souborech šablony.

Cassiopeia má dostatek pozic šablony! Pokud si myslíte, že potřebujete
další, pravděpodobně se mýlíte. Nezapomeňte, že k jedné pozici lze přiřadit
libovolný počet modulů a seřadit je na stránce se seznamem Modulů.
Dostupné pozice:

![diagram pozic šablony Cassiopeia](../../../en/images/templates/cassiopeia-templatedetails-xml/04-cassiopeia-template-positions.png)

Pozice modulů můžete zobrazit také v libovolné šabloně: v části
**Systém → Šablony webu** vyberte na panelu nástrojů tlačítko Možnosti.
Ve formuláři Možnosti nastavte pole Náhled pozic modulů na hodnotu
Povoleno. Uložte a zavřete. Přejděte na svůj web a na konec libovolné
adresy URL přidejte ?tp=1 (nebo &tp=1, pokud se v adrese URL již nachází
znak ?). Joomla zobrazí všechny dostupné pozice šablony, i ty, které
nebyly použity:

![pozice šablony Cassiopeia](../../../en/images/templates/cassiopeia-templatedetails-xml/05-templates-template-positions-by-tp.png)

### Jazyky

Jazykové soubory umožňují překlad statického textu v šabloně. Soubor
tpl_cassiopeia.ini obsahuje překlady klíčů na text pro text, který se
zobrazí uživateli. Soubor tpl_cassiopeia.sys.ini obsahuje překlady klíčů
na text pro text, který se zobrazí administrátorovi.

```xml
    <languages folder="language">
        <language tag="en-GB">en-GB/tpl_cassiopeia.ini</language>
        <language tag="en-GB">en-GB/tpl_cassiopeia.sys.ini</language>
    </languages>
```

Jazykové soubory pro výchozí anglický jazyk GB jsou uloženy ve složce
site/language/en-GB/. Ostatní jazyky by byly uloženy podobně v souborech
s odpovídajícím kódem jazyka ISO, například fr-FR pro francouzštinu ve
Francii nebo de-DE pro němčinu v Německu (což se může lišit od švýcarské
a rakouské němčiny).

### Možnosti

Šablona může nabízet možnosti zobrazení, které může
administrátor zvolit ve formuláři Šablona: Upravit styl. Například
karta Pokročilé šablony Cassiopeia umožňuje administrátorovi
změnit značku, přidat logo, vybrat schéma písem a další možnosti.

![formulář šablony pro úpravu stylu – karta Pokročilé](../../../en/images/templates/cassiopeia-templatedetails-xml/06-templates-edit-style-advanced.png)

Možnosti šablony jsou definovány v rámci struktury, která vytváří pole
uvnitř sad polí. Každá sada polí se zobrazí jako karta ve formuláři pro úpravy. Tato
struktura vytváří kartu Pokročilé zobrazenou výše.

```xml
    <config>
        <fields name="params">
            <fieldset name="advanced">
                <field
                    name="brand"
                    type="radio"
                    label="TPL_CASSIOPEIA_BRAND_LABEL"
                    default="1"
                    layout="joomla.form.field.radio.switcher"
                    filter="boolean"
                    >
                    <option value="0">JNO</option>
                    <option value="1">JYES</option>
                </field>
                ...
            </fieldset>
        </fields>
    </config>
```

Jednotlivé možnosti jsou definovány pomocí značky `<field>`. Každá `<fieldset>`
a každý parametr `<field>` v rámci `<fieldset>` vyžaduje jedinečný
název definovaný atributem **name**. Tento název
definuje samotný parametr a používá se k předávání nastavení souborům
front-endu. Každý parametr také obsahuje atribut **label** a
atribut **description**. Text popisku se zobrazuje u parametru na obrazovce
nastavení a identifikuje účel daného nastavení; podrobnější informace lze uvést v popisu.

Pole parametru může být prakticky jakýkoli typ vstupu formuláře s
odpovídajícími možnostmi. Ten se volí pomocí atributu **type**. Veškeré
potřebné možnosti, například volby přepínačů nebo výběru, jsou definovány ve značkách
`<option>`. Názvy tříd CSS lze definovat pomocí atributu **class** a
výchozí hodnotu lze definovat pomocí atributu **default**.

Níže jsou uvedeny definice možností ve výchozí šabloně Cassiopeia. V
tomto příkladu všechny popisky, popisy a možnosti používají definice
jazykových řetězců z jazykových souborů popsaných v předchozí
části a také některé z jádra Joomla!, takže je lze podle potřeby
přeložit do různých jazyků.

```xml
    <config>
        <fields name="params">
            <fieldset name="advanced">
                <field
                    name="brand"
                    type="radio"
                    label="TPL_CASSIOPEIA_BRAND_LABEL"
                    default="1"
                    layout="joomla.form.field.radio.switcher"
                    filter="boolean"
                    >
                    <option value="0">JNO</option>
                    <option value="1">JYES</option>
                </field>

                <field
                    name="logoFile"
                    type="media"
                    default=""
                    label="TPL_CASSIOPEIA_LOGO_LABEL"
                    showon="brand:1"
                />

                <field
                    name="siteTitle"
                    type="text"
                    default=""
                    label="TPL_CASSIOPEIA_TITLE"
                    filter="string"
                    showon="brand:1"
                />

                <field
                    name="siteDescription"
                    type="text"
                    default=""
                    label="TPL_CASSIOPEIA_TAGLINE_LABEL"
                    description="TPL_CASSIOPEIA_TAGLINE_DESC"
                    filter="string"
                    showon="brand:1"
                />

                <field
                    name="useFontScheme"
                    type="groupedlist"
                    label="TPL_CASSIOPEIA_FONT_LABEL"
                    default="0"
                    >
                    <option value="0">JNONE</option>
                    <group label="TPL_CASSIOPEIA_FONT_GROUP_LOCAL">
                        <option value="media/templates/site/cassiopeia/css/global/fonts-local_roboto.css">Roboto (local)</option>
                    </group>
                    <group label="TPL_CASSIOPEIA_FONT_GROUP_WEB">
                        <option value="https://fonts.googleapis.com/css2?family=Fira+Sans:wght@100;300;400;700&amp;display=swap">Fira Sans (web)</option>
                        <option value="https://fonts.googleapis.com/css2?family=Noto+Sans:wght@100;300;400;700&amp;family=Roboto:wght@100;300;400;700&amp;display=swap">Roboto + Noto Sans (web)</option>
                    </group>
                </field>

                <field
                    name="noteFontScheme"
                    type="note"
                    description="TPL_CASSIOPEIA_FONT_NOTE_TEXT"
                    class="alert alert-warning"
                />

                <field
                    name="colorName"
                    type="filelist"
                    label="TPL_CASSIOPEIA_COLOR_NAME_LABEL"
                    default="colors_standard"
                    fileFilter="^custom.+[^min]\.css$"
                    exclude="^colors.+"
                    stripext="true"
                    hide_none="true"
                    hide_default="true"
                    directory="media/templates/site/cassiopeia/css/global/"
                    validate="options"
                    >
                    <option value="colors_standard">TPL_CASSIOPEIA_COLOR_NAME_STANDARD</option>
                    <option value="colors_alternative">TPL_CASSIOPEIA_COLOR_NAME_ALTERNATIVE</option>
                </field>

                <field
                    name="fluidContainer"
                    type="radio"
                    layout="joomla.form.field.radio.switcher"
                    default="0"
                    label="TPL_CASSIOPEIA_FLUID_LABEL"
                    >
                    <option value="0">TPL_CASSIOPEIA_STATIC</option>
                    <option value="1">TPL_CASSIOPEIA_FLUID</option>
                </field>

                <field
                    name="stickyHeader"
                    type="radio"
                    label="TPL_CASSIOPEIA_STICKY_LABEL"
                    layout="joomla.form.field.radio.switcher"
                    default="0"
                    filter="integer"
                    >
                    <option value="0">JNO</option>
                    <option value="1">JYES</option>
                </field>

                <field
                    name="backTop"
                    type="radio"
                    label="TPL_CASSIOPEIA_BACKTOTOP_LABEL"
                    layout="joomla.form.field.radio.switcher"
                    default="0"
                    filter="integer"
                    >
                    <option value="0">JNO</option>
                    <option value="1">JYES</option>
                </field>
            </fieldset>
        </fields>
    </config>
```

V tomto příkladu značka `<fieldset name="advanced">` obsahuje všechny
parametry a pomocí atributu **name**
vytváří v rozhraní kartu *Pokročilé*. K vytvoření další karty v rozhraní
je zapotřebí pouze další značka `<fieldset>` s jiným atributem **name**.
S tímto vědomím je
poměrně snadné vytvořit v šabloně libovolný počet dalších karet a parametrů,
podle potřeby.

Jedním z možných využití dalších parametrů jsou přepsání nebo rozvržení
pro nadřazené či podřízené šablony.

## Shrnutí

Toto je soubor templateDetails.xml používaný šablonou Cassiopeia:

```xml
<?xml version="1.0" encoding="utf-8"?>
<extension type="template" client="site">
    <name>cassiopeia</name>
    <version>1.0</version>
    <creationDate>2017-02</creationDate>
    <author>Joomla! Project</author>
    <authorEmail>admin@joomla.org</authorEmail>
    <copyright>(C) 2017 Open Source Matters, Inc.</copyright>
    <description>TPL_CASSIOPEIA_XML_DESCRIPTION</description>
    <inheritable>1</inheritable>
    <files>
        <filename>component.php</filename>
        <filename>error.php</filename>
        <filename>index.php</filename>
        <filename>joomla.asset.json</filename>
        <filename>offline.php</filename>
        <filename>templateDetails.xml</filename>
        <folder>html</folder>
    </files>
    <media destination="templates/site/cassiopeia" folder="media">
        <folder>js</folder>
        <folder>css</folder>
        <folder>scss</folder>
        <folder>images</folder>
    </media>
    <positions>
        <position>topbar</position>
        <position>below-top</position>
        <position>menu</position>
        <position>search</position>
        <position>banner</position>
        <position>top-a</position>
        <position>top-b</position>
        <position>main-top</position>
        <position>main-bottom</position>
        <position>breadcrumbs</position>
        <position>sidebar-left</position>
        <position>sidebar-right</position>
        <position>bottom-a</position>
        <position>bottom-b</position>
        <position>footer</position>
        <position>debug</position>
    </positions>
    <languages folder="language">
        <language tag="en-GB">en-GB/tpl_cassiopeia.ini</language>
        <language tag="en-GB">en-GB/tpl_cassiopeia.sys.ini</language>
    </languages>
    <config>
        <fields name="params">
            <fieldset name="advanced">
                <field
                    name="brand"
                    type="radio"
                    label="TPL_CASSIOPEIA_BRAND_LABEL"
                    default="1"
                    layout="joomla.form.field.radio.switcher"
                    filter="boolean"
                    >
                    <option value="0">JNO</option>
                    <option value="1">JYES</option>
                </field>

                <field
                    name="logoFile"
                    type="media"
                    default=""
                    label="TPL_CASSIOPEIA_LOGO_LABEL"
                    showon="brand:1"
                />

                <field
                    name="siteTitle"
                    type="text"
                    default=""
                    label="TPL_CASSIOPEIA_TITLE"
                    filter="string"
                    showon="brand:1"
                />

                <field
                    name="siteDescription"
                    type="text"
                    default=""
                    label="TPL_CASSIOPEIA_TAGLINE_LABEL"
                    description="TPL_CASSIOPEIA_TAGLINE_DESC"
                    filter="string"
                    showon="brand:1"
                />

                <field
                    name="useFontScheme"
                    type="groupedlist"
                    label="TPL_CASSIOPEIA_FONT_LABEL"
                    default="0"
                    >
                    <option value="0">JNONE</option>
                    <group label="TPL_CASSIOPEIA_FONT_GROUP_LOCAL">
                        <option value="media/templates/site/cassiopeia/css/global/fonts-local_roboto.css">Roboto (local)</option>
                    </group>
                    <group label="TPL_CASSIOPEIA_FONT_GROUP_WEB">
                        <option value="https://fonts.googleapis.com/css2?family=Fira+Sans:wght@100;300;400;700&amp;display=swap">Fira Sans (web)</option>
                        <option value="https://fonts.googleapis.com/css2?family=Noto+Sans:wght@100;300;400;700&amp;family=Roboto:wght@100;300;400;700&amp;display=swap">Roboto + Noto Sans (web)</option>
                    </group>
                </field>

                <field
                    name="noteFontScheme"
                    type="note"
                    description="TPL_CASSIOPEIA_FONT_NOTE_TEXT"
                    class="alert alert-warning"
                />

                <field
                    name="colorName"
                    type="filelist"
                    label="TPL_CASSIOPEIA_COLOR_NAME_LABEL"
                    default="colors_standard"
                    fileFilter="^custom.+[^min]\.css$"
                    exclude="^colors.+"
                    stripext="true"
                    hide_none="true"
                    hide_default="true"
                    directory="media/templates/site/cassiopeia/css/global/"
                    validate="options"
                    >
                    <option value="colors_standard">TPL_CASSIOPEIA_COLOR_NAME_STANDARD</option>
                    <option value="colors_alternative">TPL_CASSIOPEIA_COLOR_NAME_ALTERNATIVE</option>
                </field>

                <field
                    name="fluidContainer"
                    type="radio"
                    layout="joomla.form.field.radio.switcher"
                    default="0"
                    label="TPL_CASSIOPEIA_FLUID_LABEL"
                    >
                    <option value="0">TPL_CASSIOPEIA_STATIC</option>
                    <option value="1">TPL_CASSIOPEIA_FLUID</option>
                </field>

                <field
                    name="stickyHeader"
                    type="radio"
                    label="TPL_CASSIOPEIA_STICKY_LABEL"
                    layout="joomla.form.field.radio.switcher"
                    default="0"
                    filter="integer"
                    >
                    <option value="0">JNO</option>
                    <option value="1">JYES</option>
                </field>

                <field
                    name="backTop"
                    type="radio"
                    label="TPL_CASSIOPEIA_BACKTOTOP_LABEL"
                    layout="joomla.form.field.radio.switcher"
                    default="0"
                    filter="integer"
                    >
                    <option value="0">JNO</option>
                    <option value="1">JYES</option>
                </field>
            </fieldset>
        </fields>
    </config>
</extension>
```

*Přeložil openai.com*