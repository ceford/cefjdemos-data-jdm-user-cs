<!--
{
    "source": "https://docs.joomla.org/J4.x:Module_Positions",
    "title": "Pozice modul\u016f",
    "description": " ",
    "author": ""
}
-->

## Úvod

Pozice modulů šablony jsou definovány v souboru templateDetails.xml a
používají se v souboru index.php šablony. Jedné pozici lze přiřadit několik
modulů, takže obvykle není nutné vytvářet další pozice. Pokud chcete více
pozic, budete si muset vytvořit vlastní šablonu, což zde není popsáno.

## Náhled pozic modulů

K dispozici je možnost šablony, která umožňuje zobrazit umístění modulů
v šablonách webu a administrace včetně pozic, kterým nejsou přiřazeny žádné
moduly. Aktivace této funkce:

- V nabídce administrace vyberte **Systém **→** Šablony webu**.
- Na panelu nástrojů vyberte tlačítko `Možnosti`.
- Ve formuláři Šablona: Možnosti nastavte **Náhled pozic modulů** na
  **Povoleno**.
- Uložte a zavřete.

Chcete-li zobrazit pozice modulů, je třeba k adrese URL připojit buď ?tp=1,
nebo &tp=1.

- Pokud adresa URL neobsahuje otazník, připojte ?tp=1.
- Pokud adresa URL již otazník obsahuje, připojte &tp=1.

### Pozice šablony administrace Atum

![pozice šablony Atum](../../../cs/images/modules/module-positions/01-template-positions-templates-page.png)

### Pozice šablony webu Cassiopeia

![pozice šablony Cassiopeia](../../../cs/images/modules/module-positions/02-template-positions-site-page.png)

Užitečné může být také toto schéma pozic modulů:

![schéma pozic šablony Cassiopeia](../../../en/images/modules/module-positions/03-cassiopeia-template-positions.png)

## Produkční weby

Nezapomeňte na produkčních webech změnit **Náhled pozic modulů** na
**Zakázáno**.

*Přeloženo openai.com*