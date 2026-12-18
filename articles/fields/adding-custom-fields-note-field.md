<!--
{
    "source": "https://docs.joomla.org/localhost",
    "title": "Pole pozn\u00e1mky",
    "description": " ",
    "author": ""
}
-->

## Účel

Typ pole formuláře poznámky umožňuje vytvářet nadpisy, texty, popisy a dokonce i výstražná pole. Umožňuje také vnést řád do nastavení rozšíření jejich oddělením pomocí užitečných nadpisů. Nebo přidávat popisy k určitým nastavením (bez nutnosti spoléhat se na nápovědy). Nebo přidávat jakýkoli jiný text, který chcete.

## Vytvoření pole

### Karta Obecné

![Vytvoření pole poznámky](../../../cs/images/fields/adding-custom-fields-note-field/01-fields-note-edit.png)

- **Typ** Číslo, které po výběru nelze změnit.
- **Název** Jedinečný název pole.
- **Popisek** Přeložitelný popisek pole.
- **Popis** Volitelný přeložitelný popis pole.
- **Použít pouze v podformuláři** *Ano* nebo *Ne*.
- **Nadpis poznámky** Tento nadpis se zobrazí ve formuláři pro zadávání dat.
- **Obsah poznámky** Text poznámky.
- **Třída poznámky** Libovolné existující nebo nové třídy. Výchozí *alert alert-info* vytvoří výstražné pole Bootstrapu.
- **Značka nadpisu** Vyberte ze seznamu úrovní nadpisů.
- **Zobrazit tlačítko Zavřít**  Toto pole řídí zobrazení symbolu „x“ pro zavření poznámky. Přijímá hodnotu „true“ (pro výstrahy) nebo hodnotu pro atribut data-dismiss ikony zavření Bootstrapu.

### Karta Možnosti

- **Automatické zobrazení** Zda a kde pole zobrazit:
    - **Za nadpisem**
    - **Před zobrazovaným obsahem**
    - **Za zobrazovaným obsahem**
    - **Nezobrazovat automaticky**
- **Rozvržení** Seznam dostupných rozvržení.
- **Zobrazit ve frontendu** *Ano* nebo *Ne*.

## Zadávání dat

Ve formuláři pro zadávání dat se pole poznámky zobrazuje mezi ostatními poli jako text stylizovaný podle voleb stylu nastavených v poli. Může obsahovat pokyny nebo informace.

![Zadávání dat v poli čísla](../../../cs/images/fields/adding-custom-fields-note-field/02-fields-note-data-entry.png)

**Tip:** Pomocí mechanismu řazení polí můžete seřadit pořadí poznámek mezi ostatními poli. Můžete mít několik různých polí poznámek, která vašim polím poskytnou strukturu a informace.

## Zobrazení dat

Pokud je položka *Zobrazit ve frontendu* nastavena na *Ano*, pole poznámky se zobrazí mezi ostatními poli ve frontendu. Může obsahovat obecné informace společné pro skupinu článků.

![Zobrazení pole poznámky na webu](../../../cs/images/fields/adding-custom-fields-note-field/03-fields-note-site.png)

*Přeložil openai.com*