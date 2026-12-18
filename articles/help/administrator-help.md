<!--
{
    "source": "https://docs.joomla.org/jdocmanual?manual=user&heading=help&filename=administrator-help.md",
    "title": "N\u00e1pov\u011bda pro administr\u00e1tory",
    "description": " ",
    "author": ""
}
-->

## Úvod

Téměř všechny stránky administrátorské části Joomla obsahují panel nástrojů s tlačítkem **Nápověda** v pravé horní části stránky. Pouze nástěnky nemají panel nástrojů, a tedy ani tlačítko Nápověda.

Mnoho stránek také obsahuje tlačítko označené **Přepnout vloženou nápovědu**.
To jednoduše zobrazí nebo skryje popis pole, pokud je k dispozici. Jeho účelem
je omezit množství informací na stránce, ale v případě potřeby poskytnout
připomenutí. Dále se jím zde nebudeme zabývat.

Tlačítko **Nápověda** otevře nové okno pomocí adresy URL vložené
do tlačítka. Příklad:
```
data-url="https://help.joomla.org/proxy/index.php?keyref=Help51:Articles&lang=en"
```

V tomto případě pochází obsah stránky nápovědy z externího zdroje.

## Zdroj nápovědy – web MediaWiki

MediaWiki je software používaný Wikipedií. Jedná se o svobodný software
s otevřeným zdrojovým kódem (FOSS), který používá PHP a MySQL stejně jako Joomla.
Můžete si jej sami stáhnout a nainstalovat. Teoreticky byste si mohli vytvořit
vlastní server nápovědy a používat jej místo společného serveru nápovědy Joomla.
V praxi je třeba vědět, že stránky MediaWiki vyžadují určité zpracování, aby je
bylo možné zobrazit jako stránky nápovědy.

Právě k tomu slouží **proxy**. Načte požadovanou stránku z instalace MediaWiki
a připraví ji k zobrazení jako stránku nápovědy. Původní stránku MediaWiki si
můžete prohlédnout v tomto příkladu na adrese https://docs.joomla.org/Help5.x:Articles
a pokud na ní objevíte něco nesprávného, můžete ji upravit.

## Globální URL nápovědy

Soubor **configuration.php** v kořenovém adresáři instalace Joomla obsahuje
proměnnou `$helpurl`:

```
$helpurl = 'https://help.joomla.org/proxy/index.php?keyref=Help{major}{minor}:{keyref}&lang={langcode}';
```

Při výběru tlačítka Nápověda se každá položka ve složených závorkách nahradí.
Hodnoty {major} a {minor} představují nastavení verze vaší instalace.
{langcode} je kód aktuálně vybraného jazyka administrátorské části,
kterým může být en, de nebo fr.

Proměnná {keyref} je název souboru stránky na serveru nápovědy bez jmenného
prostoru. U stránky Články je tedy příslušný název souboru *Articles*.

**Poznámka:** `https://docs.joomla.org/` je web pro úpravu stránek nápovědy.
Naproti tomu `https://help.joomla.org/proxy` je web pro načítání stránek nápovědy.

Z administrátorských formulářů Globální konfigurace nelze změnit výchozí URL
serveru nápovědy, můžete ji však změnit pomocí textového editoru.

Úplný seznam dostupných substitučních kódů:

| Kód           | Bude nahrazen                                                                    |
|---------------|----------------------------------------------------------------------------------|
| {app}         | Název aplikace (např. „Administrator“ v administrátorské části CMS Joomla)      |
| {component}   | Název komponenty (např. „com_content“ ve Správci článků)                        |
| {keyref}      | Odkaz na klíč nápovědy (po průchodu překladovým systémem)                        |
| {major}       | Číslo hlavní revize Joomla (např. „5“ v Joomla 5.6).                             |
| {minor}       | Číslo vedlejší revize Joomla (např. „1“ v Joomla 5.1)                           |
| {maintenance} | Číslo údržbové revize Joomla (např. „3“ v Joomla 5.1.1).                        |
| {language}    | Úplný kód jazyka (např. „en-GB“)                                                |
| {langcode}    | Část kódu jazyka označující jazyk (např. „en“, pokud je úplný kód „en-GB“)       |
| {langregion}  | Část kódu jazyka označující oblast (např. „GB“, pokud je úplný kód „en-GB“)      |

## Globální nápověda v budoucnu

Používání webu MediaWiki k poskytování stránek nápovědy představuje pro
správce dokumentace určitou zátěž a tento postup se může v budoucnu změnit.
Pokud ke změně dojde, zdrojem budou pravděpodobně předem vytvořené soubory
HTML přístupné po jednoduché změně zdrojové domény $helpurl.

## Vlastní lokální nápověda komponenty

Pokud máte vlastní komponentu a umíte upravovat zdrojový kód PHP a vytvářet
obsah, můžete vytvořit vlastní individuální stránky nápovědy. Jako příklad
vezměme komponentu Jdocmanual. Jelikož jde o vlastní komponentu, na webu
MediaWiki docs.joomla.org nejsou k dispozici žádné stránky nápovědy. Komponenty
třetích stran z něj nesmějí poskytovat stránky nápovědy.

Podívejte se na tento úryvek kódu ze souboru administrator/components/com_jdocmanual/src/View/Manual/ViewHtml.php:
```
        $tmpl = $app->input->getCmd('tmpl');
        if ($tmpl !== 'component') {
            ToolbarHelper::help('jdocmanual', true);
        }
```

Specifikace volání ToolbarHelper::help je následující:
```
@param $ref: The name of the target file (excluding the file extension).
@param $useComponent: Use the help file in the component directory.
@param $url: Use this URL instead of any other.
@param $component: Name of component to get Help (null for current component)
function Toolbar::help(
    string $ref,
    bool $useComponent = false,
    string $url = null,
    string $component = null
): HelpButton
Writes a help button for a given option (opens a popup window).
```

V tomto příkladu je **$ref** název souboru, který se má použít, v tomto případě
`'jdocmanual'` (musí odpovídat velikosti písmen cílového souboru), a
**$useComponent** je `true`, což znamená, že použitá stránka nápovědy bude
umístěna mezi soubory komponenty v umístění
administrator/component/com_jdocmanual/help/en-GB/jdocmanual.html

Použití souboru nápovědy uvnitř komponenty by mělo znamenat, že nápověda nikdy
nebude chybět a možná bude vždy aktuální.

## Vzdálená nápověda vlastní komponenty

Při vytváření tlačítka Nápověda jste mohli nastavit $useComponent = false a nastavit
URL tak, aby odkazovala na konkrétní umístění na vašem vlastním nebo vzdáleném webu.

```
    ToolbarHelper::help('jdocmanual', false, 'http://example.com/help/en-GB/jdocmanual.html');
```

Takže je potřeba pouze stránka HTML se správným názvem na správném místě.

*Přeložil openai.com*