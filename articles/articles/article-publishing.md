<!--
{
    "source": "https://docs.joomla.org/J6.x:_Article_Publishing",
    "title": "\u010cl\u00e1nek: \u00daprava \u2013 Publikov\u00e1n\u00ed",
    "description": " ",
    "author": ""
}
-->

## Úvod

Důležitou součástí systému pro správu obsahu (CMS) je jeho schopnost poskytovat
obsah vybraným uživatelům po vymezenou dobu. Joomla! to umožňuje pomocí úrovní
přístupu a počátečních a koncových dat publikování.

Počáteční a koncová data lze nastavit stejně pro *Vybrané* články jako pro
*Nevybrané* články. Například nový článek může být po stanovenou dobu, řekněme
30 dní, vybraný a poté se z něj stane běžný nevybraný článek. Zmizí z rozvržení
vybraných článků, ale stále se bude zobrazovat v jiných rozvrženích typu Blog
nebo Jeden článek.

Články se většinou publikují v den, kdy byly vytvořeny, a zůstávají publikované,
dokud nejsou zrušeny, archivovány nebo odstraněny.

## Snímek obrazovky

![Karta publikování formuláře pro úpravu článku](../../../cs/images/articles/article-publishing/01-articles-edit-publishing-tab.png)

Panel *Metadata* je vysvětlen v samostatném článku. Tento článek se zabývá
panelem *Publikování*.

## Panel publikování

Některá pole ve formuláři jsou určena pouze pro informaci a nelze je přímo ve
formuláři měnit. Zobrazují se na šedém pozadí. Ostatní pole lze podle potřeby
měnit.

### Zahájit publikování

Toto pole se při prvním uložení článku nastaví na aktuální datum a čas.
Pokud chcete publikování článku odložit až na budoucí datum a čas, můžete jeho
hodnotu nastavit pomocí nástroje Kalendář nebo přímou úpravou hodnot v poli.

### Ukončit publikování

Ve výchozím nastavení je toto pole prázdné. Pokud chcete, aby článek po
určitém datu a čase zmizel, použijte nástroj Kalendář nebo zadejte budoucí datum
a čas přímo do pole. V tomto okamžiku článek zmizí ze stránky. V seznamu článků
bude označen jako *Publikováno, ale platnost vypršela*.

### Zahájit vybrané

Pokud je článek označen jako *Vybraný článek*, lze toto pole nastavit tak,
aby se ve stanovený den zobrazil v rozvržení *Vybrané články*. Datum se neuloží,
pokud článek není označen jako *Vybraný článek*.

### Ukončit vybrané

Pokud je článek označen jako Vybraný článek, lze toto pole nastavit tak, aby
ve stanovený den zmizel z rozvržení *Vybrané články*. Článek zůstane publikovaný
a stále se může zobrazovat v jiných rozvrženích. V seznamu článků bude označen
jako *Vybrané, ale platnost vypršela*.

### Datum vytvoření

Toto datum se nastaví při prvním uložení článku. Můžete je změnit, pokud jste
vytvořili sérii článků v náhodném pořadí a chcete je seřadit podle data
vytvoření.

### Vytvořil

ID uživatele, který článek vytvořil, se uloží v okamžiku vytvoření a v tomto
poli se zobrazí jméno tohoto uživatele. Tvůrce můžete změnit výběrem ikony
osoby, která zobrazí vyskakovací dialog *Vybrat uživatele*. V něm můžete
vyhledat a vybrat jiného uživatele.

### Vytvořil alias

Pokud nechcete, aby se uživatelské jméno tvůrce zobrazovalo v informačním
bloku článku, můžete zde zadat alias. Zadejte alias, uložte článek a podívejte
se na něj pomocí tlačítka Náhled na panelu nástrojů.

## Naplánování publikování článku

Ve výchozím nastavení se články po uložení nastaví jako **Publikované**.
První uložení článku vytvoří data **Datum vytvoření** a
**Zahájit publikování**.

Naplánování článku spočívá v ručním nastavení data a času **Zahájit publikování**,
které publikování odloží. Můžete také nastavit data a časy pro
**Ukončit publikování**.

**Poznámka:** Aby plánování fungovalo, musí být **Stav** článku nastaven na
**Publikováno**.

Před datem Zahájit publikování jsou články považovány za **Čekající** a po datu
Ukončit publikování jsou považovány za **Expirované**. Přestože je samotný
článek nastaven jako publikovaný, Joomla pomocí nastavení zahájení a ukončení
přepíše výchozí stav publikování.

Hodnoty data a času lze zadat do polí data nebo vybrat pomocí nástroje
Kalendář, který otevřete výběrem ikony kalendáře na konci každého pole data.

![Data publikování](../../../cs/images/articles/article-publishing/02-article-schedule-publishing.png)

Kalendář se mezi dny, měsíci a roky pohybuje pomocí kláves se šipkami vpřed,
vzad, nahoru a dolů. Tlačítko **Dnes** nastaví aktuální datum. Tlačítko
**Vymazat** vymaže datum a čas.

* Vyberte požadované datum.
* Nastavte čas pomocí rozevíracích polí.
* Výběrem tlačítka Kalendář **Zavřít** nastavte vybrané datum a čas.
* Výběrem možnosti **Uložit** nebo **Uložit a zavřít** na panelu nástrojů
  uložte změny.

## Ikony zobrazení seznamu

V seznamu článků je ikona *Doporučený* obvykle buď šedý kruh, nebo
žlutá hvězda. Podobně ikona *Stav* je obvykle zelené zaškrtnutí nebo šedý
křížek. Každá z nich má nápovědu a obvyklou akcí je přepnutí stavu.

- Publikovaný a aktuální: <span class="icon-publish" aria-hidden="true"></span>
- Nepublikovaný: <span class="icon-unpublish" aria-hidden="true"></span>
- Doporučený: <span class="icon-featured" aria-hidden="true"></span>
- Nedoporučený: <span class="icon-unfeatured" aria-hidden="true"></span>

Ikony článků s naplánovanými daty zahájení a ukončení se liší.

- Publikovaný, ale čeká na zveřejnění: <span class="icon-pending" aria-hidden="true"></span>
- Publikovaný, ale jeho platnost vypršela: <span class="icon-expired" aria-hidden="true"></span>
- Doporučený, ale čeká na zveřejnění: <span class="icon-pending" aria-hidden="true"></span>
- Doporučený, ale jeho platnost vypršela: <span class="icon-expired" aria-hidden="true"></span>

V každém případě nápověda zobrazuje další informace o naplánovaných datech.

## Tipy

- Publikování článků můžete naplánovat také z frontendu.
- Naplánování je možné také prostřednictvím položky nabídky článku.
- Naplánování je k dispozici také pro kontakty a moduly.

*Přeloženo webem openai.com*