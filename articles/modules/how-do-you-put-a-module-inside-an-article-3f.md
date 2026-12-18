<!--
{
    "source": "https://docs.joomla.org/How_do_you_put_a_module_inside_an_article%3F",
    "title": "Moduly uvnit\u0159 \u010dl\u00e1nk\u016f",
    "description": " ",
    "author": ""
}
-->

## Úvod

Obvykle budete chtít nějakým způsobem propojit moduly s články.
Moduly se obvykle přiřazují k pozicím modulů a pozice modulů se
na webové stránce zobrazují podle šablony. Někdy je však užitečné
vložit modul přímo do článku. Joomla k tomu obsahuje plugin s názvem
*Content - Load Modules*. Po jeho aktivaci lze modul vložit do článku
třemi různými způsoby:

```
    {loadposition position,[style]}
    {loadmodule mod_type,the title,[style]}
    {loadmoduleid moduleId}
```

Kde `style` představuje jednu z hodnot stylu modulu na kartě Advanced
formuláře pro zadávání údajů modulu, například html, outline, table, card
nebo noCard.

## loadposition

Chcete-li vložit modul do článku, publikujte modul do určité
pozice a tuto pozici načtěte v článku následujícím způsobem:

1. Vytvořte modul a nastavte jeho pozici na ***myposition***.
    ***myposition*** může být libovolná hodnota, která není v konfliktu
    s existující pozicí šablony. Ve formuláři pro úpravu modulu zadejte
    pozici ***myposition*** a místo jejího výběru z rozevíracího seznamu
    stiskněte klávesu Enter.
2. Přiřaďte modul ke **Všem** položkám nabídky. Tím zajistíte, že se
    vždy zobrazí bez ohledu na to, jak se návštěvník k článku dostal.
    Modul se nezobrazí, dokud v článku nepoužijete příkaz k načtení
    modulu.
3. Upravte článek a vložte text ***{loadposition myposition}*** na
    místo, kde chcete modul zobrazit.

**Poznámka:** Pokud je plugin *Content - Load Modules* zakázán, text
*{loadposition myposition}* se v článku zobrazí beze změny. Název
pozice by také měl obsahovat pouze malá písmena. Použití velkých písmen
uvnitř názvu nebude fungovat.

## loadmodule

Syntaxe *{loadmodule yyy}* vyhledá první modul, jehož **typ**
odpovídá řetězci „yyy“. Modul *mod_login* tedy můžete načíst
vložením {loadmodule login} do textu. Typ není vždy zřejmý! Například
Přepínač jazyků má typ **languages**. Chcete-li zjistit typ, prohlédněte
si seznam složek modulů pomocí správce souborů/průzkumníku a odstraňte
část *mod_* z názvu složky.

Pokud chcete načíst konkrétní instanci modulu, protože máte například
více modulů přihlášení s názvy Login 1, Login 2 atd., musíte použít
{loadmodule mod_modType, modTitle}, kde **mod_modType** bude mod_login a
**modTitle** bude název/titul přiřazený vaší instanci modulu.
V uvedeném příkladu tedy použijete **{loadmodule mod_login Login 2}**.

Můžete také přidat styl, který se použije pro vykreslení modulu. Chcete-li
to provést, přidejte styl jako třetí parametr, například
{loadmodule login,Login 2,xhtml}. Pokud styl nepřidáte, žádný se
nepoužije.

## loadmoduleid

Syntaxe *{loadmoduleid z}* vyhledá modul, jehož `id` odpovídá
číslu `z`. Modul s ID 200 tedy můžete načíst vložením
*{loadmoduleid 200}* do textu. Tato varianta nepoužívá další parametry,
například parametr `style`.

## Tlačítko editoru

Pokud je aktivován plugin editor-xtd *Button - Module*, můžete použít
tlačítko editoru *Module* a vložit výše popsané značky do textu editoru
snadněji. Seznam modulů obsahuje ve sloupci Title tlačítko pro vložení
podle ID a ve sloupci Position tlačítko pro vložení podle pozice.

## Moduly uvnitř modulů

Modul lze vložit do modulu *Custom HTML*. Zpracovávají se
prostřednictvím pluginů obsahu stejným způsobem jako články.

Mohou nastat problémy s formátováním, protože styl modulu *Custom HTML*
obklopí styl vloženého modulu. Z tohoto důvodu není tlačítko editoru
*Module* dostupné v modulech typu *Custom*.

*Přeloženo openai.com*