<!--
{
    "source": "https://docs.joomla.org/J3.x:Adding_custom_fields",
    "title": "Pole kalend\u00e1\u0159e",
    "description": " ",
    "author": ""
}
-->

## Účel

Pole kalendáře poskytuje textové pole pro zadání data. Ikona vedle
textového pole vyvolá vyskakovací kalendář, který lze použít k výběru
data z grafického kalendáře.

## Vytvoření pole

Běžné parametry polí jsou popsány v samostatném článku.

* **Název** V článku můžete mít několik polí s datem, proto je třeba věnovat
pozornost nastavení názvu, aby se zabránilo nejednoznačnosti ve výstupu.
* **Štítek** Toto se zobrazuje ve výstupu. Pokud je ponecháno prázdné, nastaví se
z obsahu pole Název, ale lze jej změnit.
* **Zobrazit čas** Pokud je nastaveno na *Ano*, čas se přidá k poli data,
výběru data a datu ve výstupu. **Upozornění**: I když v výchozím datu čas
nezadáte, při aktivní možnosti *Zobrazit čas* se čas zobrazí.
* **Zástupný text** Nachází se na kartě Možnosti. Lze jej nastavit na formát data,
například *RRRR-MM-DD*, jako připomenutí požadovaného formátu a/nebo jako připomenutí,
k čemu datum slouží, například *Datum příjezdu*.

![vytvoření pole kalendáře](../../../cs/images/fields/adding-custom-fields-calendar-field/01-fields-calendar-edit.png)

**Poznámka:** V tomto příkladu slouží uvedení typu pole v názvu pouze
k demonstračním účelům. Ve vlastních názvech polí jej vynechte.

## Zadávání dat

Použití pole kalendáře je jednoduché. Datum můžete zadat v požadovaném
formátu nebo vybrat datum pomocí výběru data. Při zadávání dat je třeba
postupovat opatrně. Chyba v datu se při uložení opraví na nové datum.
Například datum 2024-14-02 se opraví na 2025-02-02.

Následující snímek obrazovky zobrazuje datum akvizice:

![zadávání dat do pole kalendáře](../../../cs/images/fields/adding-custom-fields-calendar-field/02-fields-calendar-data-entry.png)

Pole se v článku zobrazí pouze tehdy, pokud je ve formuláři pro zadávání dat
článku vyplněno.

## Zobrazení dat

Následující snímek obrazovky webu zobrazuje pole v článku. Za umístění pole
odpovídá možnost *Automatické zobrazení* a za vzhled pole odpovídá vaše šablona.

![zobrazení pole kalendáře na webu](../../../cs/images/fields/adding-custom-fields-calendar-field/03-fields-calendar-site.png)

Formáty dat jsou lokalizovány pomocí jazykových řetězců.

*Přeložil openai.com*