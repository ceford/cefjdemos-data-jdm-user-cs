<!--
{
    "source": "https://docs.joomla.org/jdocmanual?manual=user&heading=modules&filename=module-styles.md",
    "title": "Styly modul\u016f",
    "description": " ",
    "author": ""
}
-->

## Koncepty stylů

Formulář pro zadávání údajů modulu obsahuje kartu **Advanced**. Její pole se liší podle typu
modulu a můžete se o tom přesvědčit sami výběrem modulu nabídky a jeho
porovnáním s modulem přihlášení nebo modulem drobečkové navigace. Uvidíte
následující tři pole formuláře související se stylováním:

* **Module Class** je textové pole, které umožňuje přidat vlastní třídu CSS
  do značky kontejneru modulu, obvykle `<div>`.
* **Header Class** je textové pole, které umožňuje přidat vlastní třídu CSS
  do značky záhlaví, ve výchozím nastavení značky `<h3>`.
* **Module Style** je seznam, který umožňuje vybrat jeden z několika
  standardních stylů. Seznam obsahuje none, html5, outline, table, card a
  noCard. Výchozí hodnota card pochází ze stylů šablony Cassiopeia.

Možnosti *Module Style* si můžete vyzkoušet úpravou modulu a změnou
hodnoty, abyste viděli, jaký vliv má na zobrazení webu.

* **html5** vytvoří `<div class="moduletable ">`
* **none** zcela odstraní vnější `<div>` a také značku `<h3>` modulu.
* **outline** vytvoří `<div class="mod_preview_info">`, přičemž informace o pozici a stylu nahradí značku `<h3>` modulu.
* **table** vytvoří tabulkové rozvržení začínající `<table class="moduletable ">`, přičemž původní značka h3 se nyní stane značkou `<th>`.
* **card** vytvoří `<div class="sidebar-right card ">`, což je výchozí nastavení.
* **noCard** vytvoří `<div class="sidebar-right no-card ">`

## Třída modulu

V této fázi potřebujete znát alespoň něco o kaskádových stylech neboli CSS.
Pokud do pole Module Class zadáte jediné slovo, například **green**, protože
třídy CSS se podle konvence zapisují výhradně malými písmeny, a styl Module Style
nastavíte na **inherited**, výstup bude obsahovat `<div class="sidebar-right card green">`.

Vzhled webu se nijak viditelně nezmění, protože třída green není definována. Chcete-li ji definovat, vytvořte záznam v souboru user.css šablony.

V nabídce administrátora:
* Vyberte **System / Site Templates / Cassiopeia Templates and Files**.
* Na panelu *Toolbar* vyberte **New File**.
* V levém sloupci vyberte **css**, což je umístění nového souboru.
* Do pole File Name zadejte **user**.
* V seznamu File Type vyberte **css**.
* Vyberte tlačítko **Create**.

Nyní můžete otevřít složku css, najít v ní soubor user.css a otevřít jej pro úpravy.
Zadejte tyto příkazy stylu a všimněte si amerického pravopisu slova *color*:
```
.sidebar-right.card.green {
    background-color: #ddffdd;
}
.sidebar-right.card.green .card-body {
    background-color: #eeffee;
}
```

Styl mohl používat pouze `.green`, ale to by mohlo ovlivnit i další značky
s tímto stylem na jiných stránkách.

## Třída záhlaví

Vraťte se do formuláře pro úpravu modulu a do pole Header Class přidejte **blue**. Modul
se na webu viditelně nezmění, ale nadpis se nyní zobrazí jako
`<h3 class="card-header blue">`. Vraťte se k úpravě souboru user.css a přidejte záznam pro styl nadpisu:
```
.card-header.blue {
    color: navy;
}
```

Nadpis modulu je nyní tmavě modrý. Existuje několik způsobů, jak v CSS specifikovat
barvu. Nejběžnější jsou hexadecimální zápis a standardní názvy barev.
Více informací najdete jinde!

## Výzva CSS

* Změňte barvu okraje modulu na námořnickou modř!
* Změňte také spodní okraj nadpisu.
* Použijte tento styl u několika modulů namísto úprav každého zvlášť

![Příklad modulu archivovaných článků](../../../cs/images/modules/module-styles/01-modules-site-message.png)

*Přeloženo službou openai.com*

