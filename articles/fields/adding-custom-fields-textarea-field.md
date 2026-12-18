<!--
{
    "source": "https://docs.joomla.org/J3.x:Adding_custom_fields",
    "title": "Pole textov\u00e9 oblasti",
    "description": " ",
    "author": ""
}
-->

## Účel

Pole textové oblasti je oblast pro zadávání víceřádkového textu. Jednoduchá textová oblast nemá editor WYSIWYG.

### Možnosti

Speciální možnosti tohoto pole jsou:

- **Řádky** Výška viditelné textové oblasti v řádcích. Pokud není zadána, výšku určí prohlížeč. Tato hodnota neomezuje počet řádků, které lze zadat. Počet řádků je aktivní v backendu při vytváření článku nebo kontaktu či komponenty třetí strany, která podporuje vlastní pole. Tato možnost nemá vliv na velikost pole ve frontendu.
- **Sloupce** Šířka viditelné textové oblasti ve znacích. Pokud není zadána, šířku určí prohlížeč. Tato hodnota neomezuje počet znaků, které lze zadat. Počet sloupců je aktivní v backendu při vytváření článku nebo kontaktu či komponenty třetí strany, která podporuje vlastní pole. Tato možnost nemá vliv na velikost pole ve frontendu.
- **Maximální délka** Maximální počet znaků, které lze zadat.
- **Filtr** Umožňuje systému ukládat určité značky HTML nebo nezpracovaná data.

![vytvoření pole textové oblasti](../../../cs/images/fields/adding-custom-fields-textarea-field/01-fields-textarea-edit.png)

**Poznámka:** V tomto příkladu je uvedení typu pole v názvu určeno pouze pro demonstrační účely. Ve vlastních názvech polí jej vynechte.

## Zadávání dat

Jednoduše zadejte text, který se má zobrazit.

![zadávání dat do pole textové oblasti](../../../cs/images/fields/adding-custom-fields-textarea-field/02-fields-textarea-data-entry.png)

## Zobrazení dat

Následující snímek obrazovky webu ukazuje pole zobrazené v článku. Za umístění pole odpovídá možnost *Automatické zobrazení* a za vzhled pole odpovídá vaše šablona.

![zobrazení pole textové oblasti na webu](../../../cs/images/fields/adding-custom-fields-textarea-field/03-fields-textarea-site.png)

Popisek pole zahajuje jeden blok textu, pokud jste nezadali značky HTML, například `<p>...</p>`.

*Přeložil openai.com*