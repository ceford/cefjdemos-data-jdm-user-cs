<!--
{
    "source": "https://docs.joomla.org/J4.x:Multilingual_Associations",
    "title": "V\u00edcejazy\u010dn\u00e9 asociace",
    "description": " ",
    "author": ""
}
-->

## Vícejazyčné weby

Nainstalujete-li na svůj web další jazyky, můžete si myslet, že máte
vícejazyčný web. Téměř, ale ne úplně. Text zadaný člověkem musí být
přeložen člověkem. To zahrnuje například názvy a obsah článků, názvy
položek nabídek, názvy modulů a v některých případech také jejich obsah
a další položky. Stejné položky můžete jednoduše vytvořit v každém
jazyce, který používáte. Funguje to dobře, ale může to být poněkud
zdlouhavé. Právě zde se hodí komponenta Vícejazyčné asociace. Je
navržena tak, aby zobrazovala obsah v různých jazycích vedle sebe, takže
jej můžete snadno překládat z jednoho jazyka do druhého.

## Položky pro asociaci

Do asociací lze zahrnout následující položky:

- Obsah: Články a Kategorie
- Kontakty: Kontakty a Kategorie
- Nabídky: Položky nabídek
- Informační kanály: Informační kanály a Kategorie
- Ostatní: Komponenty třetích stran mohou být naprogramovány tak, aby používaly asociace.

Následující snímek obrazovky ukazuje příklad seznamu článků v angličtině
s jejich ekvivalenty v dalších jazycích.

![seznam vícejazyčných asociací](../../../cs/images/languages/multilingual-associations/01-multilingual-associations-list.png)

U posledního článku o horách zatím nebyly vytvořeny ekvivalentní články
v dalších jazycích. Chybějící články lze přeložit z původní angličtiny
na této stránce.

## Vytvoření překladu článku

Pokud jste vytvořili vícejazyčný web, vytvořili jste kategorii jazyka
pro každý jazyk a možná také článek ve výchozím jazyce. Pokud ne, učiňte
tak nyní. Příklad článku se jmenuje Hory. Asociované články můžete
vytvořit přímo z formuláře Článek: Úprava. Tento příklad místo toho
používá seznam Vícejazyčné asociace. Přeložený text pro tento příklad
byl získán pomocí služby Google Translate.

- V nabídce administrátora vyberte **Komponenty **→** Vícejazyčné asociace**.
- U článku bez asociací vyberte jedno z tlačítek ve sloupci Není asociováno, v tomto příkladu fr-FR.
- Ve formuláři Vícejazyčné asociace: Úprava asociací zadejte
  Cílový název: Montagne
- Do pole Text cílového článku zadejte nový text, přeložený nebo zkopírovaný
  a vložený z překladatelské služby.
- Nastavte Kategorii na kategorii daného jazyka, v tomto příkladu Francouzština (fr-FR) (na snímku obrazovky není zobrazena – nachází se níže).
- Na panelu nástrojů vyberte **Uložit cíl**.
- Vyberte **Zavřít**.
- Opakujte pro ostatní jazyky.

![úprava vícejazyčných asociací](../../../cs/images/languages/multilingual-associations/02-multilingual-associations-edit.png)

## Vytvoření překladu nabídky

Pokračujme v příkladu s horami:

- Vyberte **Nabídky **→** Hlavní nabídka (en-GB)** za předpokladu, že se jedná o nabídku specifickou pro váš výchozí jazyk.
- Na panelu nástrojů vyberte tlačítko **Nový**.
- Ve formuláři Nabídky: Nová položka zadejte Název: **Hory**.
- V poli Typ položky nabídky použijte tlačítko Vybrat.
- Ve vyskakovacím formuláři Typ položky nabídky vyberte **Články **→** Jeden článek**.
- V poli Vybrat článek použijte tlačítko Vybrat.
- V seznamu Vybrat článek vyberte **Hory**.
- V rozevíracím seznamu Jazyk vyberte **Angličtina (en-GB)**.
- Uložte.
- Vyberte kartu **Asociace**.
- Pro každý jazyk použijte tlačítko **+Vytvořit** k vytvoření ekvivalentní
  přeložené položky nabídky.
  - Zadejte přeložený **Název**.
  - Ujistěte se, že je Nabídka nastavena na nabídku vybraného jazyka.
  - **Uložit a zavřít**

## Zobrazení webu

Otevřete nebo znovu načtěte zobrazení webu a zkontrolujte, zda se vaše
nabídky a články zobrazují podle očekávání.

![zobrazení vícejazyčných asociací na webu](../../../cs/images/languages/multilingual-associations/03-multilingual-associations-site.png)

*Přeložil openai.com*