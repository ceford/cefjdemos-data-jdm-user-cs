<!--
{
    "source": "https://docs.joomla.org/J4.x:Language_Overrides",
    "title": "P\u0159eps\u00e1n\u00ed jazyka",
    "description": " ",
    "author": ""
}
-->

## Umístění jazykových souborů

Většina jazykových souborů Joomla! se nachází v jazykových složkách, jedna
v kořenu webu a druhá ve složce správce. Každý jazyk má vlastní podsložku
založenou na jazykových kódech standardu RFC3066. Každé rozšíření ukládá své
překlady s názvem odvozeným od názvu rozšíření. Několik příkladů:

    siteroot/language/en-GB/com_content.ini
    siteroot/administrator/language/en-GB/com_content.ini
    siteroot/administrator/language/en-GB/com_content.sys.ini

Soubory obsahují řádky skládající se z klíče a jeho překladu:

    COM_CONTENT="Articles"
    COM_CONTENT_ADD_NEW_MENU_ITEM="New Menu Item"
    COM_CONTENT_ARTICLE_CONTENT="Content"
    COM_CONTENT_ARTICLES_TABLE_CAPTION="Table of Articles"
    COM_CONTENT_ARTICLES_TITLE="Articles"

Kód PHP Joomla používá klíč. Ten je za běhu nahrazen přeloženým textem.
Soubor .ini obsahuje překlady používané rozšířením. Soubory sys.ini
obsahují překlady používané Joomlou ke správě rozšíření. Jazykový soubor
může obsahovat stovky řádků.

Rozšířením třetích stran se doporučuje ukládat jejich jazykové soubory do
jazykových složek uvnitř rozšíření. Tam jsou chráněny před odstraněním,
pokud se správce rozhodne odinstalovat jazyk. Příklad:

    siteroot/components/com_countrybase/language/en-GB/com_countrybase.ini
    siteroot/administrator/components/com_countrybase/language/en-GB/com_countrybase.ini
    siteroot/administrator/components/com_countrybase/language/en-GB/com_countrybase.sys.ini

**Nikdy neupravujte žádný jazykový soubor jádra Joomla! ani rozšíření
třetí strany! Veškeré provedené změny budou při příští aktualizaci ztraceny.
Pokud si přejete změnit znění některé jazykové položky, použijte oficiální
komponentu Přepsání jazyka.**

Přepsání jazyka jsou náhradní překlady jazykových klíčů jádra nebo rozšíření.
Jedná se o jednotlivé překlady, jeden nebo dva, nikoli o celý soubor!
Přepsání jazyka pro daný jazyk jsou uložena v jednom souboru:

    siteroot/language/overrides/en-GB.override.ini
    siteroot/language/overrides/fr-FR.override.ini
    siteroot/language/overrides/de-DE.override.ini

    siteroot/administrator/language/overrides/en-GB.override.ini
    siteroot/administrator/language/overrides/fr-FR.override.ini
    siteroot/administrator/language/overrides/de-DE.override.ini

### Pořadí načítání jazyků

Při každém načtení stránky se nejprve načtou překlady jazyka en-GB.
Tím se zajistí, že uživatelé webu neuvidí žádné klíče. Pokud se používá
jiný jazyk, překlady tohoto jazyka se načtou jako další a nahradí překlady
en-GB. Ostatní jazyky mají při vytváření překladů obvykle zpoždění za en-GB,
takže uživatelé mohou mezi slovy nebo frázemi ve svém jazyce občas vidět
anglická slova nebo fráze.

Nakonec se načtou překlady ze souboru s přepsáním jazyka. To umožňuje webu
používat alternativní slova nebo fráze podle místních podmínek.

## Přepsání jazyka

Někdy můžete chtít nahradit jednu přeloženou jazykovou položku něčím,
co lépe odpovídá místním podmínkám. Běžným případem je vytvoření přepsání
šablony nebo rozvržení, do kterého chcete přidat obsah používající nový
jazykový klíč. Následující příklad ukazuje případ, kdy byl do rozvržení
odhlášení přihlašovacího modulu přidán určitý text, jak je popsáno v článku
o rozvrženích šablon. Alternativní rozvržení obsahuje tento kód:

```html
<p class="text-center">
Your session will expire at <br><?php echo $endTime; ?>
</p>
```

U vícejazyčného webu používajícího angličtinu, francouzštinu a němčinu je
třeba kód změnit:

```html
<p class="text-center">
<?php echo Text::_('TPL_CASSIOPEIA_MOD_LOGIN_SESSION_EXPIRES_AT')?><br><?php echo $endTime; ?>
</p>
```

Poznámka: Pokud jste postupovali podle výukového programu o rozvrženích
šablon, možná již máte klíč TPL_CASSIOPEIA_MOD_LOGIN_LAYOUT_EXPIRES, který
se překládá jako Expires. Ten je však použit v souboru
siteroot/administrator/language/overrides.

Nový klíč lze nyní přeložit do jednotlivých jazyků. Překlady budou uloženy
v souboru siteroot/language/overrides.

- Vyberte **Systém **→** Panel správy **→** Přepsání jazyka**
- Vyberte svůj jazyk a umístění Web.
- Vyberte tlačítko **Nový** a vyplňte formulář. V tomto příkladu je
  jazykový klíč **TPL_CASSIOPEIA_MOD_LOGIN_SESSION_EXPIRES_AT** a text může
  být **Vaše relace vyprší v**
- Uložte formulář a zavřete jej.
- Postup překladu zopakujte pro každý jazyk.

![formulář pro úpravu přepsání jazyka](../../../cs/images/languages/language-overrides/01-language-overrides-edit.png)

Nakonec zkontrolujte, zda byl překlad použit.

![Výsledek přepsání v přihlašovacím formuláři webu](../../../en/images/languages/language-overrides/02-language-overrides-custom-logout.png)

*Přeloženo openai.com*

