<!--
{
    "source": "https://docs.joomla.org/J3.x:Adding_custom_fields",
    "title": "Pole SQL",
    "description": " ",
    "author": ""
}
-->

## Účel

Pole SQL poskytuje rozbalovací seznam položek získaných z databázového
dotazu. Chcete-li toto pole používat, musíte vědět, jak sestavit dotaz, a měli
byste jej otestovat v phpMyAdmin.

## Vytvoření pole

Speciální možnosti tohoto pole jsou:

- **Více hodnot** Umožňuje vybrat více hodnot. Pokud je nastaveno na *Ano*, seznam
zobrazuje 4 položky. V opačném případě zobrazuje 1 položku. V obou případech
je k dispozici dlouhý seznam, kterým lze při výběru procházet – pokud je tato
možnost aktivována.
- **Dotaz** SQL dotaz, který poskytne data pro rozbalovací seznam.
Dotaz musí vracet dva sloupce; jeden s názvem „value“, který bude obsahovat
hodnoty položek seznamu, a druhý s názvem „text“, který bude obsahovat text
v rozbalovacím seznamu.

V tomto příkladu se používá tabulka obsahující seznam názvů zemí. Toto je
dotaz:
```
SELECT `id` AS value, `title` AS text
FROM `#__countrybase_countries`
WHERE `state` = 1
ORDER BY `title` ASC
```

![Vytvoření pole SQL](../../../cs/images/fields/adding-custom-fields-sql-field/01-fields-sql-edit.png)

**Poznámka:** V tomto příkladu je uvedení typu pole v názvu určeno pouze pro
účely demonstrace. Ve vlastních názvech polí je vynechte.

## Zadávání údajů

Jednoduché – vyberte ze seznamu.

![Zadávání údajů do pole SQL](../../../cs/images/fields/adding-custom-fields-sql-field/02-fields-sql-data-entry.png)

## Zobrazení údajů

Následující snímek obrazovky webu ukazuje pole zobrazené v článku. Za umístění
pole odpovídá možnost *Automatické zobrazení* a za vzhled pole odpovídá vaše
šablona.

![Zobrazení pole SQL na webu](../../../cs/images/fields/adding-custom-fields-sql-field/03-fields-sql-site.png)

Výstupem je jedna položka nebo seznam položek (názvů zemí) oddělených čárkami,
který následuje za popiskem pole (Země původu).

*Přeložil openai.com*