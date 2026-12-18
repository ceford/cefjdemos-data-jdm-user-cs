<!--
{
    "source": "https://docs.joomla.org/J4.x:Privacy_Setup",
    "title": "Nastaven\u00ed ochrany soukrom\u00ed",
    "description": " ",
    "author": ""
}
-->

## Komponenta ochrany soukromí

Komponenta ochrany soukromí slouží ke správě informací týkajících se ochrany
soukromí a ke shromažďování žádostí o informace nebo žádostí o odstranění
informací. Je založena na e-mailových adresách, takže se nejzřejměji vztahuje
na registrované uživatele, kteří musí během registrace zadat e-mailovou adresu.
Vztahuje se také na údaje neregistrovaných uživatelů, jejichž e-mailové adresy
byly zadány prostřednictvím komponenty Kontakty. Neimplementuje souhlas s
používáním cookies nebo sledováním vyžadovaný nařízením GDPR.

Při shromažďování osobně identifikovatelných informací byste měli zajistit:

- Uživatel je informován, proč tyto informace požadujete, jasným
  a snadno srozumitelným jazykem.
- Uživatel ví, jaké údaje o něm shromažďujete.
- Uživatel ví, k čemu budete údaje používat.
- Uživatel aktivně souhlasil s používáním údajů.

Tyto informace jsou obvykle popsány v článku Zásady ochrany soukromí.

## Panel ochrany soukromí

Panel ochrany soukromí poskytuje přehled **Žádostí o ochranu soukromí**
a **Stavu ochrany soukromí** na webu. Přístup:

- V nabídce administrátora vyberte **Uživatelé → Ochrana soukromí**.

![panel ochrany soukromí](../../../cs/images/privacy/privacy-setup/01-privacy-dashboard.png)

V panelu ochrany soukromí jsou ve výchozím nastavení zobrazeny dva moduly:

### Žádosti o ochranu soukromí

Tento modul poskytuje přehled aktuálních žádostí o informace.

### Stav ochrany soukromí

Tento modul zobrazuje stav možností, kterým by se měli vlastníci webu věnovat:

- **Publikované zásady ochrany soukromí** nastavte článek Zásady ochrany
  soukromí v zásuvném modulu **Systém – Souhlas s ochranou soukromí**.
- **Publikovaná položka nabídky formuláře žádosti** nastavte položku nabídky,
  která ověřeným uživatelům umožní odesílat žádosti.
- **Nevyřízené naléhavé žádosti** kontrolujte potvrzené žádosti starší, než je
  stáří určené v parametrech komponenty (ve výchozím nastavení 14 dní),
  a upozorněte vlastníka webu na žádosti vyžadující naléhavou pozornost.
- **Odesílání e-mailů povoleno** web musí být schopen odesílat e-maily,
  aby mohl zpracovávat žádosti o informace.
- **Šifrování databáze** toto je relevantní v případě použití vzdálené databáze.

## Zásuvný modul: Systém – Souhlas s ochranou soukromí

Pokud je tento zásuvný modul zakázán, panel Stav ochrany soukromí na
ovládacím panelu zobrazí, že Zásady ochrany soukromí jsou **Nedostupné**,
a nabídne odkaz na formulář úprav zásuvného modulu. Po povolení zásuvný modul
vyžaduje, aby každý nový uživatel registrující se na vašem webu souhlasil se
Zásadami ochrany soukromí. Všichni stávající uživatelé budou přesměrováni do
svého uživatelského profilu, kde mohou souhlas udělit.

Nastavení souhlasů:

- V nabídce administrátora vyberte **Domovský ovládací panel **→** Zásuvné
  moduly**.
- Vyhledejte zásuvný modul **Systém – Souhlas s ochranou soukromí** (nezaměňujte
  jej se zásuvným modulem Soukromí – Souhlasy).
- Vyberte jej a otevřete formulář pro zadávání údajů zásuvného modulu.

![zásuvný modul systém – souhlas s ochranou soukromí](../../../cs/images/privacy/privacy-setup/02-plugin-system-privacy-consent.png)

- Nastavte **Stav** na **Povoleno**.
- Volitelné: Vyberte nebo vytvořte článek, na který bude odkazovat registrační
  formulář. Případně nastavte Typ ochrany soukromí na Položka nabídky a vyberte
  nebo vytvořte položku nabídky.
- Vyberte kartu **Platnost** a pomocí možnosti **Přepnout vloženou nápovědu**
  zobrazte vysvětlení jednotlivých polí. Povolte a upravte parametry, **pokud**
  si přejete, aby souhlasy po zvoleném počtu dní vypršely.

### Poznámky k souhlasu s ochranou soukromí pro vícejazyčné weby:

**Krátké zásady ochrany soukromí a zpráva při přesměrování** Pokud použijete
výchozí text, zobrazí se v jazyce uživatele. Vlastní text nelze přeložit. Pokud
chcete text upravit a zobrazovat jej ve více jazycích, ponechte toto pole prázdné
a použijte funkci přepsání jazykových řetězců Joomla k úpravě jazykových řetězců
`PLG_SYSTEM_PRIVACYCONSENT_NOTE_FIELD_DEFAULT` a
`PLG_SYSTEM_PRIVACYCONSENT_REDIRECT_MESSAGE_DEFAULT`
pro každý nainstalovaný jazyk.

**Článek o ochraně soukromí** a **Položka nabídky ochrany soukromí** Pokud
tento článek nebo položku nabídky propojíte s alternativami v jiných jazycích,
zásady ochrany soukromí se uživateli zobrazí ve správném jazyce.

## Zásuvný modul: Uživatel – Obchodní podmínky

Po povolení tento zásuvný modul vyžaduje, aby každý nový uživatel registrující
se na vašem webu souhlasil s obchodními podmínkami používání vašeho webu.
Všichni stávající uživatelé budou přesměrováni do svého uživatelského profilu,
kde mohou souhlas udělit.

Tento zásuvný modul není ve výchozím nastavení povolen. Chcete-li jej povolit:

- V nabídce administrátora vyberte **Domovský ovládací panel → Zásuvné moduly**.
- Vyhledejte zásuvný modul **Uživatel – Obchodní podmínky**.
- Vyberte jej a otevřete formulář pro zadávání údajů zásuvného modulu.
- Nastavte **Stav** na **Povoleno**.
- Volitelné: Vyberte nebo vytvořte článek, na který bude odkazovat registrační
  formulář.

### Uživatel – Poznámky k podmínkám pro vícejazyčné weby

**Stručné podmínky** Pokud použijete výchozí text, zobrazí se
v jazyce uživatele. Vlastní text není možné přeložit. Pokud chcete text
přizpůsobit a zobrazovat jej ve více jazycích, měli byste toto pole
ponechat prázdné a použít funkci jazykových přepsání Joomly k úpravě
jazykových řetězců `PLG_USER_TERMS_NOTE_FIELD_DEFAULT` pro každý
nainstalovaný jazyk.

**Článek s podmínkami** Pokud tento článek přidružíte
k alternativám v dalších jazycích, zásady ochrany osobních údajů se
uživateli zobrazí ve správném jazyce.

## Zobrazení souhlasu při registraci uživatele

Tyto dva pluginy se na registračním formuláři uživatele zobrazí takto:

![zobrazení souhlasů s ochranou osobních údajů na webu](../../../en/images/privacy/privacy-setup/03-privacy-consents-site.png)

## Položka nabídky: Žádost o informace o ochraně osobních údajů

Registrovaní uživatelé mohou prostřednictvím položky nabídky požádat
o souhrn informací nebo o odstranění údajů. Nastavte ji následujícím
způsobem:

- V nabídce administrace vyberte **Nabídky **→** Spodní nabídka** (použijte
  nabídku, která je pro vás nejvhodnější).
- Zadejte vhodný **Název**, například: **Žádost o informace o ochraně osobních údajů**.
- Pomocí tlačítka **Vybrat** otevřete dialogové okno s typy položek nabídky.
- V části **Ochrana osobních údajů** vyberte položku **Vytvořit žádost**.
- Nastavte pole **Přístup** na **Registrovaní**.
- **Uložit a zavřít**.

Přejděte na zobrazení webu a ověřte, že se položka nabídky nezobrazuje,
když nejste přihlášeni, a že se zobrazí po přihlášení. Použijte odkaz
a vyzkoušejte možnost **Exportovat**. Možnost **Odstranit** můžete
později vyzkoušet pomocí testovacího účtu. Pokud existuje čekající žádost,
zobrazí se chybová zpráva:

„Žádost o vaše informace nebylo možné vytvořit. Pro tuto e-mailovou
adresu a typ žádosti již existuje aktivní žádost o informace.
Aktualizace této žádosti získáte od vlastníka webu.“

## Položka nabídky: Potvrzení žádosti o ochranu osobních údajů

Pro účely SEF můžete vytvořit skrytou položku nabídky, pomocí které
uživatel žádost potvrdí. Tato položka bude obsažena v odkazu zaslaném
e-mailem.

- V nabídce administrace vyberte **Nabídky **→** Skrytá nabídka** (vytvořte
  skrytou nabídku bez přiřazené pozice modulu nebo viz níže).
- Zadejte vhodný **Název**, například: **Potvrzení žádosti o ochranu osobních údajů**.
- Pomocí tlačítka **Vybrat** otevřete dialogové okno s typy položek nabídky.
- V části **Ochrana osobních údajů** vyberte položku **Potvrdit žádost**.
- Pokud nemáte skrytou nabídku, použijte hlavní nabídku a na kartě
  Typ odkazu nastavte **Zobrazit v nabídce** na **Ne**.
- **Uložit a zavřít**.

## Položky nabídky administrace

Prohlédněte si ostatní položky nabídky komponenty Ochrana osobních údajů.

### Žádosti o ochranu osobních údajů v administraci

Tato obrazovka je centrálním místem pro zpracování a správu žádostí
uživatelů o informace. Pokyny ke zpracování žádostí naleznete
v souvisejícím článku o pracovním postupu ochrany osobních údajů.

![žádosti o informace o ochraně osobních údajů](../../../cs/images/privacy/privacy-setup/04-privacy-information-requests.png)

### Funkce rozšíření

Tato obrazovka shromažďuje a zobrazuje informace o funkcích souvisejících
s ochranou osobních údajů, které uvádějí jednotlivá rozšíření. Jejím
účelem je pomoci při přípravě dokumentace, jako je článek se zásadami
ochrany osobních údajů nebo článek s podmínkami poskytování služby.

![žádosti o informace o ochraně osobních údajů](../../../cs/images/privacy/privacy-setup/05-privacy-extension-capabilities.png)

Obsah stránky pochází z jazykových řetězců v jádře, v komponentě ochrany
osobních údajů a v pluginech, které implementují událost
onPrivacyCollectAdminCapabilities. Patří sem:

- Ověřování
- CAPTCHA
- Instalátor
- Ochrana osobních údajů
- Systém
- Uživatel

Informace se zobrazí v jazyce vybraném pro přihlášení
do administrace.

### Souhlasy

Tato obrazovka zobrazuje seznam souhlasů, od nejnovějších po nejstarší.
Zobrazí se v jazyce použitém ve formuláři souhlasu, obvykle během
registrace. Konkrétního uživatele můžete vyhledat podle jména. Upozorňujeme,
že souhlas s podmínkami webu zde není zaznamenán. Ten se nachází pouze
v protokolu akcí uživatelů.

![souhlasy s ochranou osobních údajů](../../../cs/images/privacy/privacy-setup/06-privacy-consents.png)

*Přeložil openai.com*