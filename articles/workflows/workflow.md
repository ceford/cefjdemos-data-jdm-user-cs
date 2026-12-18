<!--
{
    "source": "https://docs.joomla.org/J4.x:Workflow",
    "title": "Publika\u010dn\u00ed pracovn\u00ed postup",
    "description": " ",
    "author": ""
}
-->

## Úvod

V Joomla je pracovní postup posloupností kroků v životě článku od jeho
vzniku až po zánik. Tyto kroky obvykle provádějí různí lidé s různými
odpovědnostmi. Například ve světě novin vezme redaktor od reportéra článek a
zkontroluje jeho přesnost, gramatiku, čitelnost a délku a případně provede další
úpravy. Redaktor poté předá článek šéfredaktorovi, který jej může přijmout nebo
odmítnout, rozhodnout, kam jej v novinách umístit, a tak dále.

Komponenta Pracovní postup se používá k přidání **fází** článkům a k rozšíření
statických stavů (nezveřejněno, zveřejněno, v koši a archivováno) pomocí
**přechodů**. Statické stavy a přechody se zaznamenávají odděleně, takže
pracovní postupy lze podle potřeby povolit nebo zakázat, aniž by to ovlivnilo
stav obsahových položek. Pracovní postupy se povolují nebo zakazují na stránce
*Články: Možnosti* na kartě *Integrace*.

Existuje stránka s výukovým kurzem obsahujícím kroky k vytvoření ukázkového
pracovního postupu: [Scénáře pracovních postupů](jdocmanual?article=user/workflows/workflow-scenarios).

## Pojmy a definice

- *Pracovní postup:* Pracovní postup je úplná posloupnost kroků. Pro různé
  účely lze vytvořit několik různých pracovních postupů. Komponenta Pracovní
  postup obsahuje *Základní pracovní postup* a ukázková data Blog obsahují
  složitější *Pracovní postup blogu*.
- *Fáze:* Fáze je umístění v rámci pracovního postupu. Nezveřejněný článek může
  být například ve Fázi 1: V přípravě nebo ve Fázi 2: Připraven ke kontrole a
  tak dále. Fáze položky se zaznamenává v databázi.
- *Přechod:* Přechod je změna z jedné fáze do jiné, obvykle do následující fáze
  pracovního postupu, ale může vést i do předchozí nebo počáteční fáze.
- *Stav:* Stav článku může být nezveřejněný, zveřejněný, v koši nebo
  archivovaný. Stav lze změnit provedením přechodu pracovního postupu za
  předpokladu, že uživatel má oprávnění stav změnit.
- *Kategorie:* Pokud se používají pracovní postupy, lze na kartě *Pracovní
  postup* ve formuláři *Článek: Upravit kategorii* vybrat konkrétní pracovní
  postup pro kategorii.

## Seznam pracovních postupů

Pokud jsou pracovní postupy povoleny, lze seznam dostupných pracovních postupů
zobrazit výběrem položky **Obsah → Pracovní postupy** v nabídce administrace.

![Seznam pracovních postupů](../../../cs/images/workflows/workflow/01-workflows-list.png)

- **Stav** pracovního postupu může být Povoleno, Zakázáno nebo V koši.
- **Název** je odkaz na formulář pro úpravu pracovního postupu.
- Položka **Výchozí** se používá pro nové položky, které nejsou přiřazeny ke
  kategorii s definovaným pracovním postupem.
- Položka **Fáze** je tlačítko zobrazující počet fází a odkaz na seznam fází
  pracovního postupu.
- Položka **Přechody** je tlačítko zobrazující počet přechodů a odkaz na seznam
  přechodů pracovního postupu.
- **ID** je číselná hodnota pracovního postupu používaná interně.

## Fáze

Fáze jsou přístupné prostřednictvím seznamu *Pracovní postupy*. Vyberte žluté
tlačítko zobrazující počet fází.

![Seznam fází pracovního postupu](../../../cs/images/workflows/workflow/02-workflow-stages-list.png)

Výběrem názvu fáze ji můžete upravit.

![Formulář pro úpravu fáze pracovního postupu](../../../cs/images/workflows/workflow/03-workflow-stage-edit.png)

## Přechody

V pracovních postupech články přecházejí z jedné fáze do jiné. Přechody se
spravují prostřednictvím seznamu *Přechody*.

![Seznam přechodů](../../../cs/images/workflows/workflow/04-workflow-transitions-list.png)

- *Aktuální fáze* určuje, kde tento přechod začíná.
- *Cílová fáze* určuje, kde tento přechod končí.

### Fáze přechodu

*Aktuální* a *Cílová* fáze se nastavují ve formuláři *Upravit přechod*:

![Formulář pro úpravu přechodu](../../../cs/images/workflows/workflow/05-workflow-transition-edit.png)

Karta *Akce přechodu* se používá k určení *stavu*, ve kterém se položka bude
nacházet po dokončení přechodu.

![Karta akcí formuláře pro úpravu přechodu](../../../cs/images/workflows/workflow/06-workflow-transition-edit-actions-tab.png)

- **Stav zvýraznění** Určuje, zda bude položka *zvýrazněna*.
- **Stav zveřejnění** Vyberte ze seznamu cílový stav.

Karta *Oznámení přechodu* se používá k určení, zda se pro daný stav odešle
oznámení. Pokud byl například článek napsán, ale potřebuje korekturu, lze
redaktorovi odeslat e-mail s upozorněním.

![Karta oznámení formuláře pro úpravu přechodu](../../../cs/images/workflows/workflow/07-workflow-transition-edit-notifications-tab.png)

- **Odeslat oznámení** Pokud je nastaveno na *Ano*, zobrazí se další pole.
- **Další text zprávy** Přidejte další text zprávy nebo použijte jazykový řetězec,
  aby byl text zprávy přeložitelný.
- **Skupiny uživatelů** Vyberte, kdo oznámení obdrží, například všichni uživatelé
  ve skupině uživatelů *Redaktoři*.
- **Uživatelé** Vyberte jednotlivé uživatele, kteří toto oznámení obdrží.

### Oprávnění

Karta oprávnění řídí přístup k tomuto přechodu pro vybrané skupiny uživatelů.
Oprávnění se obvykle dědí z nastavení oprávnění v části
*Články: Možnosti*.

### Pluginy přechodů pracovních postupů

Pluginy pracovních postupů se používají pro akce vyvolané přechody. Přejděte na
**Systém → Pluginy** a změňte filtr *- Vybrat typ -* na *workflow*.
Každý z těchto pluginů lze v případě potřeby deaktivovat.

![Seznam pluginů pracovních postupů](../../../cs/images/workflows/workflow/08-workflow-plugins.png)

- **Workflow Featuring** Tato akce provádí změnu stavu článku
  *Doporučený* z *Ano* na *Ne*.
- **Workflow Notification** Tato akce odesílá uživateli upozornění,
  že změna fáze vyžaduje pozornost.
- **Workflow Publishing** Tato akce provádí změnu stavu článku z jednoho
  na jiný z těchto stavů: *Publikovaný*, *Nepublikovaný*, *V koši* nebo
  *Archivovaný*. Pokud uživatel nemá oprávnění ke změně stavu, akce selže
  s vysvětlující zprávou. Přechod, který změnu stavu vyžádal, bude přesto
  úspěšný!

## Kategorie

Články lze přiřadit ke kategoriím. Ty odpovídají určitému pracovnímu postupu
a lze je různými způsoby přizpůsobit. Můžete nastavit stav, nadřazenou
kategorii a také omezit přístup i oprávnění.
Tato možnost není dostupná na obrazovce pracovních postupů. Chcete-li ji
použít, přejděte na **Obsah → Kategorie**. Poté otevřete libovolnou kategorii
a zobrazí se karta *Pracovní postupy*.

![Pracovní postup kategorie při úpravě článku](../../../cs/images/workflows/workflow/09-workflow-categories-blog.png)

### Příklad

Některé články musí být dostupné pouze administrátorům nebo uživatelům
s vyšší úrovní oprávnění.

- Vytvořte kategorii s názvem *Omezené*
- Nastavte všechna oprávnění na *Povoleno* pro administrátory nebo uživatele s vyšší úrovní oprávnění.
- Přesuňte příslušné články do kategorie *Omezené*.

Tím se nemusí nastavovat oprávnění u jednotlivých článků.

## Verze

Když je pracovní postup povolen, pole spravovaná pracovním postupem jsou
z verzování vyloučena (například „stav“ a „doporučený“), aby se předešlo
konfliktům oprávnění.

## Příklady

K dispozici jsou konkrétní příklady znázorňující použití pracovních postupů
pro různé skupiny uživatelů:

- [Příklad 1](jdocmanual?article=user/workflows/workflow-example-1) využívá
  výchozí skupiny uživatelů Autor, Editor a Vydavatel k přípravě položek
  pro informační bulletin.
- [Příklad 2](jdocmanual?article=user/workflows/workflow-example-2) využívá
  vlastní skupiny uživatelů k přípravě položek pro schůze výboru.

*Přeložil openai.com*

