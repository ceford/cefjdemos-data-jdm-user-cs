<!--
{
    "source": "https://docs.joomla.org/J3.x:Adding_custom_fields",
    "title": "Barevn\u00e9 pole",
    "description": " ",
    "author": ""
}
-->

## Účel

Pole Barva poskytuje výběr pro vizuální volbu barvy. Pole zobrazuje výslednou
hexadecimální hodnotu.

## Vytvoření pole

Speciální možnosti tohoto pole:

- **Třída pole** Nastavte na *w-auto*, aby pole bylo právě tak široké, aby se do něj vešel vzorek a hodnota.

![Vytvoření barevného pole](../../../cs/images/fields/adding-custom-fields-color-field/01-fields-color-edit.png)

**Poznámka:** V tomto příkladu je zahrnutí typu pole v názvu určeno pouze pro
účely demonstrace. Ve vlastních názvech polí jej vynechte.

## Zadávání dat

Pokud víte, že hexadecimální čísla jsou tvořena číslicemi od 0 do 9 a poté
písmeny od a do f a že dvojice čísel představují červenou, zelenou a modrou
složku, můžete zadat hexadecimální hodnotu barvy. Například #00ff00 znamená
žádnou červenou, maximální zelenou a žádnou modrou. Nebo můžete pomocí kurzoru
vizuálně vybrat barvu.

![Zadávání dat barevného pole](../../../cs/images/fields/adding-custom-fields-color-field/02-fields-color-data-entry.png)

## Zobrazení dat

Následující snímek obrazovky webu ukazuje pole zobrazené v článku. Možnost
*Automatické zobrazení* určuje umístění pole a za vzhled pole odpovídá vaše
šablona.

Výchozím zobrazením dat je hexadecimální hodnota barvy, což není příliš
užitečné. Jednoduchým řešením je vytvořit přepsání šablony pro plugin polí /
color. Stačí nahradit tento řádek:
```
echo htmlentities($value);
```

těmito řádky:
```
$value = htmlentities($value);
echo '<span style="background-color: ' . $value . ';"> ' . $value . '</span>';
```

A před hexadecimální hodnotou se zobrazí vzorek s barvou pozadí dané hodnoty.

Vyhledejte položku **Barva květiny**.

![Zobrazení barevného pole na webu](../../../cs/images/fields/adding-custom-fields-color-field/03-fields-color-site.png)

*Přeloženo webem openai.com*