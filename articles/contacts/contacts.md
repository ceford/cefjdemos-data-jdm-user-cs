<!--
{
    "source": "https://docs.joomla.org/contacts.md",
    "title": "Kontakty",
    "description": " ",
    "author": ""
}
-->

## Úvod

Kontakt je soubor osobních údajů o jednotlivci. Takové informace můžete chtít
zpřístupnit na svých webových stránkách k veřejnému nebo soukromému zobrazení.
Můžete například chtít uvést klíčové členy své organizace nebo komunity.
Komponenta Kontakt systému Joomla! je určena právě k tomuto účelu. Umožňuje vám
uvádět osoby a jejich osobní údaje na vašich webových stránkách, přičemž nemusí
jít nutně o registrované uživatele. Můžete také povolit komukoli nebo pouze
registrovaným uživatelům, aby těmto osobám posílali e-maily.

Příkladem použití osobních údajů může být stránka WikiPedia o parlamentních
výborech Spojeného království. Uvidíte na ní seznamy výborů s vyskakovacími
informacemi o jednotlivých předsedech. Pokud přejdete na odkaz libovolného
výboru, zobrazí se seznam členů s vybranými informacemi o každém jednotlivci.
Chcete-li něco podobného vytvořit v systému Joomla, nastavíte kategorie a
podkategorie pro každý výbor. Například takto:

```
House of Commons
- Business
- Culture
- ...
House of Lords
- Communications
- Constitution
- ...
```

Každý člen výboru má další informace, které nejsou součástí výchozích údajů –
politickou příslušnost, například Konzervativní stranu, Labouristickou stranu
nebo SNP, a volební obvod, tedy oblast země, kterou zastupuje. Tyto položky lze
shromažďovat pomocí vlastních polí.

Při shromažďování a zobrazování osobních údajů je nutná opatrnost.
Jednotlivci mohou být velmi citliví na zpřístupnění jakýchkoli informací
online.

## Údaje kontaktu

Kontakty se vytvářejí prostřednictvím stránky se seznamem kontaktů. Chcete-li
přidat novou položku, vyberte na panelu nástrojů tlačítko `Nový`. K dispozici je
také plugin **Uživatel – Tvůrce kontaktu**, který automaticky vytvoří kontakt,
když se zaregistruje nový uživatel.

Ve formuláři **Kontakty: Upravit* zadejte všechny dostupné údaje o kontaktu.

![snímek obrazovky zadávání údajů](../../../cs/images/contacts/contacts/01-contact-data-entry.png)

**Poznámky:**

Na snímku obrazovky byla do pole **Pozice** zadána hodnota *Předseda*, což
dávalo smysl v kontextu seznamu členů výboru v kategorii, ale nedává to smysl
v kontextu seznamu doporučených kontaktů, který se skládá ze všech předsedů
všech výborů. Je třeba zadat konkrétnější údaj: *Předseda výboru pro kulturu,
média a sport*.

Do polí **První...**, **Druhé..** a **Třetí řadicí pole** je třeba pro každou
položku přidat slova, aby bylo možné řazení podle uživatelem definovaného pořadí,
například podle běžného pořadí příjmení a jména. Tomu se věnuje pozdější část
tohoto článku.

Karta **Různé informace** obsahuje pole pro úpravu textu s krátkým osobním
prohlášením.

Karta **Další** obsahuje vlastní pole *Strana* a *Volební obvod*.

Karta **Formulář** obsahuje nastavení kontaktního e-mailového formuláře. Pokud
není zadána e-mailová adresa, toto pole se nezobrazí.

## Zobrazení kontaktů

Komponenta Kontakt poskytuje čtyři položky nabídky pro zobrazení údajů o
kontaktech:

* Jeden kontakt
* Doporučené kontakty
* Seznam kontaktů v kategorii
* Seznam všech kontaktů ve stromu kategorií

Je dobré vyzkoušet každý typ položky nabídky a zjistit, jak vypadá výsledný
výstup. Několik příkladů:

### Seznam všech kategorií ve stromu kategorií kontaktů

V tomto případě se strom kategorií skládá z nadřazené kategorie a dvou
podkategorií:
```
House of Commons
- Business Committee
- Culture Committee
```

![všechny kategorie ve stromu kategorií](../../../en/images/contacts/contacts/02-contact-all-committees.png)

Druhý řádek každé položky pochází z popisu kategorie.

Pokud vyberete jeden z odkazů na výbory, stránka výboru může vypadat takto:

![kontakty v kategorii](../../../en/images/contacts/contacts/03-contact-culture-committee.png)

Rozvržení není zcela podle představ. Bylo by vhodné přidat náhledový obrázek
každého jednotlivce a lépe uspořádat podrobnosti. To lze provést přepsáním
šablony (později).

### Seznam kontaktů v kategorii

Pro obchodní výbor je k dispozici položka nabídky Seznam kontaktů v kategorii.
To způsobí použití odlišného rozvržení:

![seznam kontaktů kategorie](../../../en/images/contacts/contacts/04-contact-category-list.png)

Lepší, ale stále ne zcela správné! Ke zmenšení stylu obrázku bylo nutné použít
přepsání stylů. Opět se zdá, že by mohlo být užitečné přepsání šablony.

### Doporučené kontakty

V tomto příkladu byli předsedové všech výborů označeni jako doporučení.

![doporučené kontakty](../../../en/images/contacts/contacts/05-contact-featured.png)

## Pořadí řazení

Pořadí, ve kterém se kontakty zobrazují, lze nastavit v možnostech komponenty
Kontakt nebo v položce nabídky. Pokud je nastaveno pořadí v položce nabídky,
má přednost před nastavením komponenty. K dispozici jsou následující nastavení:
* **Jméno** Jméno kontaktu. Nemusí být vhodné pro řazení podle abecedy.
* **Řadicí jméno** Jedná se o tři *řadicí pole* ve formuláři údajů kontaktu,
    která byla zmíněna výše.
* **Pořadí** Pořadí, ve kterém se kontakty zobrazují v seznamu kontaktů.
* **Pořadí doporučených kontaktů** Doporučené kontakty se zobrazují před ostatními
    kontakty, jinak se však kontakty zobrazují v pořadí seznamu.

*Přeložil openai.com*