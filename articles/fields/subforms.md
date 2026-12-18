<!--
{
    "source": "https://docs.joomla.org/jdocmanual?manual=user&heading=fields&filename=subform.md",
    "title": "Pole podformul\u00e1\u0159e",
    "description": " ",
    "author": ""
}
-->

## Účel

Pole podformuláře umožňuje seskupit vybraná pole do opakovatelného seznamu.

## Vytvoření pole

Nejprve vytvořte pole potřebná v podformuláři. V tomto příkladu je použito pole Kalendář (Datum pořízení), textové pole (Cena) a pole Barva (Barva květu) pro seznam několika exemplářů.

**Chyba:** V kódu pole Kalendář se nachází chyba, která při druhém uložení článku způsobí kritickou chybu. Abyste se tomuto problému vyhnuli, nastavte u pole Kalendář hodnotu *Zobrazit čas* na *Ano*.

Speciální možnosti tohoto pole:

- **Název** a **Popisek** V tomto příkladu jsou nastaveny na *Exempláře*.
- **Pole** Přidejte postupně pole požadovaná v podformuláři. Každý řádek
obsahuje rozevírací seznam dostupných polí a přepínač Ano/Ne pro vykreslení hodnot.
Pořadí položek lze změnit pomocí ikony pro přetažení.

![Vytvoření podformuláře](../../../cs/images/fields/subforms/01-fields-subform-edit.png)

**Poznámka:** V tomto příkladu je uvedení typu pole v názvu pouze pro
demonstrační účely. Ve vlastních názvech polí jej vynechte.

## Zadávání dat

Ve formuláři pro zadávání dat je třeba přidat řádek pro každý exemplář. Každý řádek
obsahuje pole Kalendář, textové pole a pole Barva.

![Zadávání dat podformuláře](../../../cs/images/fields/subforms/02-fields-subform-data-entry.png)

## Zobrazení dat

V článku má podformulář s názvem Exempláře jeden řádek pro každý exemplář.
Na tomto snímku obrazovky vyhledejte položku **Exempláře**:

![Zobrazení podformuláře na webu](../../../cs/images/fields/subforms/03-fields-subform-site.png)

*Přeloženo serverem openai.com*