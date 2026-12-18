<!--
{
    "source": "https://docs.joomla.org/J6.x:Workflow_Scenarios_Example_1",
    "title": "P\u0159\u00edklad pracovn\u00edho postupu 1",
    "description": " ",
    "author": ""
}
-->

## Úvod

Pracovní postup se skládá z *fází* a *přechodů* mezi těmito fázemi. U každého
článku je v databázi zaznamenána aktuální fáze, která se používá k identifikaci
pracovního postupu a přechodů používaných tímto pracovním postupem.

Jeden web může mít mnoho pracovních postupů. Zde je jako příklad použit
*pracovní postup newsletteru*, který vysvětluje, jak se na tvorbě článku
newsletteru mohou podílet tři osoby s různými rolemi. Příklad používá výchozí
uživatelské skupiny Joomla Autor, Editor a Vydavatel. To má jeden problém:
Autor může zobrazit pouze publikované články, takže nemůže znovu upravovat
nepublikované články. Metoda, jak se tomuto problému vyhnout, je popsána v
[Příkladu 2](jdocmanual?article=user/workflows/workflow-example-2).

![Seznam pracovních postupů](../../../cs/images/workflows/workflow-example-1/01-example-1-workflows-list.png)

Všimněte si, že *Základní pracovní postup* je nastaven jako *Výchozí*. To může
mít problematické důsledky, které jsou popsány dále v tomto článku!

## Uživatelé

- *Arthur* je uživatel přiřazený do **Skupiny Autorů** Joomla. Může vytvářet nové
  články a upravovat vlastní články, ale nemůže upravovat články napsané jinými
  uživateli ani měnit stav článků. Nemůže tedy publikovat vlastní články. Jeho
  úkolem je vytvářet koncepty nových článků.
- *Eddie* je uživatel přiřazený do **Skupiny Editorů** Joomla. Může upravovat
  články vytvořené kterýmkoli jiným uživatelem, včetně Arthura i sebe. Také
  nemůže měnit stav článku. Jeho úkolem je kontrolovat články odeslané Eddiem,
  ověřovat jejich přesnost, pravopis a gramatiku, kvalitu obrázků a podobně.
- *Pru* je uživatelka přiřazená do **Skupiny Vydavatelů** Joomla. Může dělat
  vše, co mohou dělat Eddie a Arthur. Kromě toho může měnit stav článku. Jejím
  úkolem je rozhodnout, zda je článek vhodný k publikování, a publikovat jej.

## Fáze

V tomto pracovním postupu jsou čtyři fáze:

![Seznam pracovních postupů](../../../cs/images/workflows/workflow-example-1/02-example-1-workflow-stages.png)

- **Koncept** je fáze vytvořená Arthurem pro nový článek.
- **Kontrola** je fáze, ve které Eddie převezme kontrolu a provede korekturu obsahu.
- **Schválení** je fáze, ve které Pru převezme kontrolu a rozhodne, zda je
  článek dostatečně kvalitní pro publikování.
- **Publikování** je fáze, kdy byl článek schválen a publikován.

Formuláře pro zadávání údajů fáze vyžadují jen malé vysvětlení, pouze Název a Popis.

## Přechody

Mezi každou fází jsou zapotřebí dva přechody: jeden pro návrat do předchozí
fáze, pokud je zapotřebí další práce v předchozí fázi, a druhý pro přechod
do další fáze. Pro řešení vyřazení článku jsou zapotřebí další přechody:

![Seznam pracovních postupů](../../../cs/images/workflows/workflow-example-1/03-example-1-workflow-transitions.png)

- **Koncept/Kontrola** pro přesun fáze z Konceptu do Kontroly.
- **Kontrola/Koncept** pro návrat fáze z Kontroly do Konceptu.
- **Kontrola/Schválení** pro přesun fáze ze Schválení do Kontroly.
- **Schválení/Kontrola** pro návrat fáze ze Schválení do Kontroly.
- **Kontrola/Publikování** pro přesun fáze do Publikováno a změnu stavu článku
  na *Publikováno*.
- **Publikování** pro nastavení stavu článku na *Publikováno*, když přechod
  provede Autor nebo Editor.
- **Zrušit publikování** pro změnu stavu článku na *Nepublikováno*.
- **Archivovat** pro změnu stavu článku na *Archivováno*.
- **Přesunout do koše** pro změnu stavu článku na *V koši*.

Poslední tři přechody umožňují Pru změnit stav článku, když už není potřeba.

### Úprava přechodu

Formulář pro zadání údajů má čtyři karty, počínaje kartou *Přechod*:

![Seznam pracovních postupů](../../../cs/images/workflows/workflow-example-1/04-example-1-edit-transition.png)

- **Název** Nejlepší je použít v názvu aktuální a cílovou fázi.
- **Aktuální fáze** Fáze před provedením přechodu.
- **Cílová fáze** Fáze po provedení přechodu.
- **Poznámka** Libovolné vysvětlující poznámky, které pomohou objasnit přechod.

#### Karta *Akce přechodu*:

![Seznam pracovních postupů](../../../cs/images/workflows/workflow-example-1/05-example-1-edit-transition-actions.png)

- **Stav zvýraznění** Určete stav zvýraznění, který má mít položka po
  provedení tohoto přechodu. Pokud uživatel, který tento přechod pravděpodobně
  provede, nemá oprávnění zvýrazňovat články, ponechte hodnotu *-Nevybráno-*.
- **Stav publikování** Určete stav publikování, který má mít položka po
  provedení tohoto přechodu. Pokud uživatel, který tento přechod pravděpodobně
  provede, nemá oprávnění měnit stav článku, ponechte hodnotu *-Nevybráno-*.

#### Karta *Oznámení*:

![Seznam pracovních postupů](../../../cs/images/workflows/workflow-example-1/06-example-1-edit-transition-notification.png)

- **Odeslat oznámení** Nastavte na *Ano* tam, kde jsou oznámení nutná,
  například když Arthur potřebuje upozornit Eddieho, že je článek připraven ke kontrole.
- **Další text zprávy** Toto je obecný dodatečný text, který má příjemci pomoci.
- **Uživatelské skupiny** Můžete zvolit odeslání oznámení jedné nebo více uživatelským
  skupinám, případně žádné skupině a místo toho odeslat oznámení jednotlivcům.
- **Uživatelé** Vyberte jednotlivé uživatele ze seznamu uživatelů.

#### Karta *Oprávnění*:

Všimněte si, že u role *Autor* je nastavení *Spustit přechod* nastaveno na Povoleno (zděděno). Tato nastavení neměňte u jiných přechodů, které by Autor neměl používat, protože by to ovlivnilo také redaktory a vydavatele.

## Kategorie článku

Každému článku je při prvním uložení přiřazen pracovní postup. Pokud je článek nejprve
přiřazen ke kategorii, která má vybraný pracovní postup, je přiřazen k tomuto
pracovnímu postupu. V opačném případě je přiřazen k výchozímu pracovnímu postupu. To může být
problematické, protože komponenta Pracovní postupy neposkytuje možnost změnit pracovní postup
po jeho přiřazení. Změnit jej může superuživatel pomocí hromadné
akce na stránce se seznamem článků. 

### Vytvoření kategorie Newsletteru

Pro zobrazení Newsletteru jako blogu kategorie a zajištění přiřazení článků
Newsletteru k pracovnímu postupu Newsletteru je zapotřebí nová kategorie Newsletteru.

![Seznam pracovních postupů](../../../cs/images/workflows/workflow-example-1/07-example-1-newsletter-category.png)

## Položka nabídky Newsletter

Aby návštěvníci webu Newsletter viděli, musí být domovskou stránkou nebo na něj musí odkazovat
položka nabídky. Podle tohoto příkladu vytvořte novou položku nabídky typu
*Blog kategorie* s použitím kategorie *Newsletter*. 

Vyzkoušejte položku nabídky webu. Pravděpodobně se zobrazí prázdná stránka s touto zprávou:

<div class="alert alert-info">
V této kategorii nejsou žádné články. Pokud se na této stránce zobrazují podkategorie, mohou obsahovat články.
</div>

## Přihlášení jako Arthur

Pamatujete si Arthura, autora? Po přihlášení by se na stránce Newsletteru mělo zobrazit
tlačítko označené **Nový článek**. Výběrem této možnosti vytvořte nový článek.

### Vytvoření článku

Vyplňte formulář pro úpravu článku stejně jako u jakéhokoli článku. Před
prvním uložením se však podívejte na kartu *Publikování*.

- **Fáze pracovního postupu** by měla být nastavena na **Spustit přechod** *Koncept/Kontrola*.
- **Kategorie** by měla být nastavena na *Newsletter*.

Po dokončení úprav článku vyberte *Uložit* nebo *Uložit a zavřít*.

<div class="alert alert-danger">Po zavření článku jej Arthur již nemůže upravovat,
protože uživatelé ve skupině Autor nemohou zobrazovat nepublikované články.</div>

## Přihlášení jako Eddie

Redaktor Eddie má oprávnění zobrazovat nepublikované články, takže stránka Newsletteru mu
zobrazuje všechny nepublikované položky, které může upravovat.

### Kontrola článku

Vyberte článek vytvořený Eddiem a proveďte všechny potřebné změny, aby byl lepší.
Až budete spokojeni, nastavte na kartě *Publikování*:

- **Fáze pracovního postupu** by měla být nastavena na **Spustit přechod** *Kontrola/Schválení*.

Na rozdíl od Arthura, který po uložení svůj článek nevidí, může Eddie článek znovu zobrazit a upravit.
Může také nastavit přechod pro další fázi na Schválení/Publikování. Přechod bude fungovat,
ale článek nebude publikován, protože Eddie nemá oprávnění k publikování.

## Přihlášení jako Pru

Po nastavení fáze Schválení v pracovním postupu by Pru měla obdržet zprávu s výzvou k akci.
Přihlaste se tedy jako Pru, zkontrolujte článek a nastavte jeho fázi pracovního postupu na
**Spustit přechod** *Publikovat*. Článek uložte pomocí možnosti *Uložit a zavřít*,
abyste zobrazili výsledek publikování. Odhlaste se, abyste výsledek viděli bez odkazu Upravit,

Dodatečná poznámka: je zapotřebí další fáze, která Pru umožní vrátit fázi
z Publikování na Kontrolu, pokud chce, aby Eddie něco opravil.

## Pracovní postup backendu

Uživatelské skupiny Autor, Editor a Vydavatel jsou určeny pro použití ve frontendu. 
Problém u Arthura spočívá v tom, že nemůže přistupovat ke svým konceptům článků z
frontendu, protože jeho uživatelská skupina nemá přístup k prohlížení
nepublikovaných článků. 

Přístup do backendu můžete povolit všem členům těchto skupin následovně:

- Přejděte na stránku **Globální konfigurace**.
- Vyberte kartu **Oprávnění**.
- Vyberte *Autor* a nastavte **Přihlášení správce** na *Povoleno*.
- **Uložit**
- Přejděte na stránku **Články: Možnosti**.
- Vyberte kartu **Oprávnění**.
- Vyberte *Autor* a nastavte **Přístup k administračnímu rozhraní** na *Povoleno*.

Arthur, Eddie a Pru se tak budou moci přihlásit do backendu s přístupem k
položkám obsahu. Zjednodušený hlavní panel:

![Hlavní panel pro Arthura](../../../cs/images/workflows/workflow-example-1/08-example-1-backend-home.png)

Arthur však bude mít přístup ke svým konceptům článků:

![Seznam článků pro Arthura](../../../cs/images/workflows/workflow-example-1/09-example-1-backend-articles.png)

Všimněte si, že Arthur nemůže upravit poslední položku v seznamu, protože nejde
o jeden z jeho vlastních článků. Název článku není odkazem. Stejně tak Arthur
nemůže upravovat žádnou z existujících kategorií, protože k tomu nemá oprávnění,
a ani tyto kategorie proto nejsou odkazy. Může vytvořit novou kategorii, ale ta
je nepublikovaná a nemůže ji publikovat!

## Oprava nesprávného pracovního postupu

Pokud článek přiřadíte k nesprávnému pracovnímu postupu, máte k dispozici dvě
metody, jak tento problém opravit.

### Metoda superuživatele

- Přejděte do seznamu **Články**.
- Zaškrtněte políčko u problematického článku.
- Na panelu nástrojů vyberte tlačítko **Akce**.
- Ze seznamu vyberte tlačítko **Dávka**.
- V dialogovém okně *Dávkové zpracování vybraných článků* vyberte možnost **Změnit fázi**.
- Vyberte vhodný cílový pracovní postup a fázi.
- Vyberte tlačítko **Zpracovat**.

![Seznam článků pro Arthura](../../../en/images/workflows/workflow-example-1/10-example-1-backend-batch.png)

### Alternativní metoda

Případně můžete upravit databázovou tabulku pomocí phpMyAdminu nebo podobného
nástroje.

Požadované informace:

- ID článku z posledního sloupce v seznamu článků.
- ID fáze v požadovaném pracovním postupu z posledního sloupce seznamu
  fází pracovního postupu, který chcete použít.

V phpMyAdminu:

- Procházením tabulky #__workflow_associations vyhledejte hodnotu item_id, která obsahuje
  ID vašeho článku.
- Změňte hodnotu stage_id na ID fáze, které jste vyhledali v požadovaném
  pracovním postupu.

Vraťte se do seznamu článků a ověřte, že problematická položka nyní používá
správný pracovní postup.

*Přeloženo openai.com*