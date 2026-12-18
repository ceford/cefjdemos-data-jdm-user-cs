<!--
{
    "source": "https://docs.joomla.org/J4.x:Site_Modules",
    "title": "Moduly webu",
    "description": " ",
    "author": ""
}
-->

## Úvod

Moduly jsou lehká a flexibilní rozšíření používaná k vykreslování úryvků
informací v **polích** rozmístěných kolem komponenty na stránce. Známým
příkladem je přihlašovací modul. Moduly se přiřazují k jednotlivým
položkám nabídky, takže se můžete rozhodnout, zda modul zobrazit nebo
skrýt podle toho, kterou stránku uživatel právě prohlíží.

Některé moduly jsou propojené s komponentami. Například modul **Nejnovější
články** je propojen s komponentou obsahu a zobrazuje odkazy na nejnovější
články. Moduly nemusí být propojené s komponentami. Nemusí být propojené
dokonce vůbec s ničím a mohou obsahovat pouze statické HTML nebo text.

Může existovat více instancí stejného modulu. Můžete například použít
jednu instanci modulu Náhodný obrázek na některých stránkách a jinou
instanci na jiných stránkách, přičemž každá používá k výběru obrázků jinou
složku.

## Pozice modulů

Moduly se přiřazují k pozici na stránce definované používanou šablonou.
Následující obrázek znázorňuje schematické rozvržení šablony
Cassiopeia:

![Diagram pozic šablony Cassiopeia](../../../en/images/modules/site-modules/01-cassiopeia-template-positions.png)

Následující seznam zobrazuje dostupné pozice modulů podle názvu:

```xml
    <positions>
        <position>topbar</position>
        <position>below-top</position>
        <position>menu</position>
        <position>search</position>
        <position>banner</position>
        <position>top-a</position>
        <position>top-b</position>
        <position>main-top</position>
        <position>main-bottom</position>
        <position>breadcrumbs</position>
        <position>sidebar-left</position>
        <position>sidebar-right</position>
        <position>bottom-a</position>
        <position>bottom-b</position>
        <position>footer</position>
        <position>debug</position>
    </positions>
```

## Přidání základního modulu

Základní moduly jsou ty, které jsou dodávány s novou instalací systému
Joomla. Od dodavatelů třetích stran jsou k dispozici tisíce dalších
modulů. Řekněme, že chcete zobrazit náhodný obrázek, aby byly vaše
stránky pro návštěvníky zajímavější. V nabídce administrátora vyberte
**Obsah → Moduly webu**, abyste zobrazili seznam aktuálně používaných
modulů webu:

![Seznam modulů webu](../../../cs/images/modules/site-modules/02-cassiopeia-modules-list.png)

Vyberte tlačítko Nový, abyste zobrazili seznam modulů webu dostupných
k instalaci:

![Dostupné moduly webu](../../../cs/images/modules/site-modules/03-cassiopeia-modules-available.png)

Posuňte stránku dolů a vyberte modul Náhodný obrázek. Otevře se editační
formulář **Moduly: Náhodný obrázek**, který můžete vyplnit.

![Modul náhodného obrázku](../../../cs/images/modules/site-modules/04-cassiopeia-module-random-image.png)

- **Název** Toto pole je povinné.
- **Typ obrázku** Výchozí hodnota je jpg.
- **Složka s obrázky** Zadejte cestu ke složce, která skutečně obsahuje obrázky
  vybraného typu.
- **Odkaz** URL adresa, na kterou se uživatel přesměruje po výběru obrázku.
- **Šířka** Vynutí zobrazení všech obrázků s touto šířkou v pixelech.
- **Výška** Ponechte prázdné, aby byl zachován poměr stran obrázku.
- **Pozice** Vyberte pozici modulu, na které se modul skutečně zobrazí
  na stránce. Na obrázku byla vybrána pozice sidebar-right.
- **Uložit a zavřít** Nebo pomocí tlačítka Nápověda na panelu nástrojů zjistěte, k čemu slouží
  ostatní pole.

## Pořadí modulů

Po uložení možná budete muset změnit pořadí modulů ve zvolené pozici.
Postupujte následovně:

- v seznamu modulů vyberte ikonu Řazení sloupců v záhlaví tabulky modulů,
  což je kombinovaný trojúhelník směřující nahoru/dolů. Tabulka se seřadí
  a zobrazí se symboly pro uchopení položek, svislé tři tečky. Opětovným
  výběrem pořadí řazení obrátíte! Symbol řazení sloupce se změní:
  trojúhelník nahoru označuje běžné pořadí řazení, trojúhelník dolů
  označuje opačné pořadí řazení.
- Uchopte svislé tři tečky u modulu Náhodný obrázek a přetáhněte je nahoru
  nebo dolů. Uvolněte je, až budou v požadované pozici.

## Zobrazení webu

![Zobrazení modulu náhodného obrázku na webu](../../../cs/images/modules/site-modules/05-cassiopeia-module-random-image-site.png)

Zkontrolujte vzhled webu. V tomto případě by bylo vhodné obrázek
zarovnat na střed. To lze provést následovně:

- Vraťte se do editačního formuláře a vyberte kartu Rozšířené.
- Do pole Třída modulu zadejte text-center a uložte změny.
- Výsledek zobrazíte opětovným načtením stránky webu.

Hotovo?

## Seznam základních modulů

- **Články – Archivované** Tento modul zobrazuje seznam kalendářních
  měsíců obsahujících archivované články. Po změně stavu článku na
  Archivováno se tento seznam automaticky vygeneruje.
- **Články – Kategorie** Tento modul zobrazuje seznam kategorií
  z jedné nadřazené kategorie.
- **Články – Kategorie** Tento modul zobrazuje seznam článků
  z jedné nebo více kategorií.
- **Články – Nejnovější** Tento modul zobrazuje seznam nejnověji
  publikovaných a aktuálních článků.
- **Články – Nejčtenější** Tento modul zobrazuje seznam publikovaných
  článků s nejvyšším počtem zobrazení.
- **Články – Aktuality** Modul Aktuality zobrazí pevně stanovený
  počet článků z konkrétní kategorie.
- **Články – Související** Tento modul zobrazuje další články,
  které souvisejí se zobrazeným článkem. Tyto souvislosti jsou určeny
  pomocí klíčových slov. Všechna klíčová slova aktuálního článku jsou
  vyhledávána ve všech...
- ** Bannery** Modul Bannery zobrazuje aktivní bannery z
  komponenty.
- **Drobečková navigace** Tento modul zobrazuje drobečkovou navigaci.
- **Vlastní** Tento modul umožňuje vytvořit vlastní modul pomocí
  WYSIWYG editoru.
- **Zobrazení kanálu** Tento modul umožňuje zobrazovat syndikovaný
  kanál.
- **Patička** Tento modul zobrazuje informace o autorských právech Joomla!.
- **Přepínač jazyků** Tento modul zobrazuje na vašem webu přepínač
  dostupných jazyků obsahu.
- **Nejnovější uživatelé** Tento modul zobrazuje nejnověji registrované
  uživatele.
- **Přihlášení** Tento modul zobrazuje přihlašovací formulář pro uživatelské jméno a heslo. Zobrazuje také odkaz pro obnovení zapomenutého hesla. Pokud je povolena registrace uživatelů (v Uživatelé → Správa → Možnosti),...
- **Nabídka** Tento modul zobrazuje nabídku na webu.
- **Náhodný obrázek** Tento modul zobrazuje náhodný obrázek z vámi
  vybrané složky.
- **Chytré vyhledávání** Toto je vyhledávací modul pro systém Chytré
  vyhledávání.
- **Statistiky** Modul Statistiky zobrazuje informace o instalaci vašeho
  serveru spolu se statistikami uživatelů webu a počtem článků ve vaší
  databázi.
- **Syndikované kanály** Modul Chytrá syndikace vytváří
  syndikovaný kanál pro stránku, na které je modul zobrazen.
- **Štítky – Oblíbené** Tento modul zobrazuje štítky použité na webu
  v seznamu nebo v podobě oblaku. Štítky lze řadit podle názvu nebo podle
  počtu označených položek a omezit na konkrétní časové období.
- **Štítky – Podobné** Modul Podobné štítky zobrazuje odkazy na další
  položky s podobnými štítky. Lze určit míru podobnosti.
- **Kdo je online** Modul Kdo je online zobrazuje počet
  anonymních uživatelů (hostů) a registrovaných uživatelů (přihlášených
  uživatelů), kteří právě přistupují na web.
- **Rámec** Tento modul zobrazuje okno iframe na zadaném umístění.

*Přeložil openai.com*