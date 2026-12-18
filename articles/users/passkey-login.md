<!--
{
    "source": "https://docs.joomla.org/WebAuthn_Passwordless_Login",
    "title": "P\u0159ihl\u00e1\u0161en\u00ed pomoc\u00ed p\u0159\u00edstupov\u00e9ho kl\u00ed\u010de",
    "description": " ",
    "author": ""
}
-->

## Úvod

Přihlášení pomocí přístupového klíče, dříve známé jako Web Authentication nebo
stručně WebAuthn, umožňuje uživateli bezpečně se přihlásit na web bez použití
hesla, přestože uživatelské jméno je stále potřeba. Využívá silnou kryptografii
způsobem, který je mimořádně odolný vůči nejčastějším problémům s hesly:

* někdo ho uhádl (útok hrubou silou)
* někdo ho zachytil (útok typu man-in-the-middle)
* někdo vás oklamal, abyste ho prozradili (phishingový útok)
* někdo ho prolomil poté, co získal kopii dat z vaší databáze
  (útoky typu SQL injection)
* někdo ho ukradl.

Přihlášení pomocí přístupového klíče je nejen velmi bezpečné, ale také velmi
uživatelsky přívětivé! Už si nemusíte pamatovat dlouhá hesla ani používat
správce hesel. Vše, co potřebujete, je *autentizátor*, někdy také nazývaný
*passkey*.

Autentizátor může mít mnoho podob, fyzických i virtuálních. Může jít o
samostatný hardwarový klíč připojující se k vašemu zařízení přes USB, Bluetooth
nebo NFC. Může jím být samotné zařízení, které odemkne svůj vestavěný
autentizátor pomocí kódu PIN, čtečky otisků prstů, skenu obličeje nebo podobné
biometrické kontroly.

Tato funkce již funguje na zařízeních se systémy Android a iOS/iPadOS a
pracujeme na jejím zpřístupnění také ve Windows. Vaším autentizátorem může být
dokonce váš telefon — v současnosti je to možné s telefony Android, ale tato
funkce brzy přijde také na zařízení se systémy iOS / iPadOS.

Přihlášení pomocí přístupového klíče funguje pouze přes HTTPS a jen tehdy, když
vaše stránka používá platný a důvěryhodný certifikát. Nemusíte se obávat, že
budete muset utrácet další peníze; bezplatné služby, jako je Let's Encrypt,
jsou obvykle integrovány do ovládacích panelů webhostingu a s přihlášením
pomocí přístupového klíče fungují bez problémů.

Přihlášení pomocí přístupového klíče využívá kryptografii veřejného klíče,
stejnou osvědčenou technologii, která chrání vaše stránky pomocí HTTPS,
zabezpečuje vaše bankovní údaje a podobně. Soukromý klíč nikdy neopustí
autentizátor. Vaše stránka ukládá pouze veřejný klíč. I kdybyste se stali
obětí úniku dat, útočníkovi zůstane prakticky nepoužitelný veřejný klíč; jeho
prolomení by mu zabralo tisíce až miliony let výpočetního času procesoru,
zatímco prolomení hashe pevného hesla, které si dokážete zapamatovat, vyžaduje
jen několik minut nebo hodin.

Přihlášení pomocí přístupového klíče je budoucností ověřování. Snadné,
bezpečné a bez starostí. Přesný opak pevných hesel.

Následující obrázek zobrazuje hardwarové zařízení vložené do portu USB
notebooku. V únoru 2022 stálo 15 £.

![fotografie hardwarového zařízení](../../../en/images/users/passkey-login/01-hardware-device.jpg)

Přihlášení pomocí přístupového klíče používá systémový plugin, který je ve
výchozím nastavení povolen. Ve výchozích přihlašovacích obrazovkách Joomla 4
a novějších verzí se zobrazí tlačítko **Přihlásit se pomocí přístupového klíče**,
jak je znázorněno na přihlašovací obrazovce administrátora:

![zabezpečený přihlašovací formulář administrátora](../../../cs/images/users/passkey-login/02-login-form.png)

## Konfigurace uživatele

Uživatel se nejprve musí zaregistrovat pomocí běžného uživatelského jména a
hesla. Po přihlášení přejděte do formuláře uživatelského profilu. Pro
administrátora:

- Vyberte **Uživatelská nabídka → Upravit účet → Přihlášení pomocí přístupového klíče**, 
  abyste zobrazili formulář, v němž zpočátku nejsou zaregistrovány žádné autentizátory.
- Vyberte **Přidat nový přístupový klíč**

Přesné zobrazení dalšího kroku závisí na vašem prohlížeči. Obvykle se zobrazí
upozornění, zpráva nebo okno s žádostí o výběr typu autentizátoru, případně
pokud používáte hardwarový autentizátor připojený k vašemu zařízení, připomínka,
abyste stiskli tlačítko na hardwarovém autentizátoru. Z bezpečnostních
a praktických důvodů je doba povolená pro aktivaci autentizátoru poměrně krátká:
60 sekund.

![výzva hardwarového autentizátoru při zabezpečeném přihlášení administrátora](../../../en/images/users/passkey-login/03-hardware-prompt.png)

Jakmile autentizátor odemknete — klepnutím na tlačítko, naskenováním otisku prstu
nebo obličeje, zadáním kódu PIN či kombinací uvedených možností v závislosti
na vašem autentizátoru — zpráva zmizí, autentizátor se zaregistruje a obrazovka
se zobrazí takto:

![zabezpečené přihlášení administrátora s registrovaným autentizátorem](../../../cs/images/users/passkey-login/04-registered-authenticator.png)

Je velmi důležité si uvědomit, že autentizátory můžete registrovat nebo
odebírat pouze u svého vlastního uživatelského účtu. Z bezpečnostních důvodů
nemůže ani superuživatel registrovat, upravovat nebo přidávat autentizátory
u jiných uživatelských účtů.

### Autentikátory

Můžete použít jakýkoli autentikátor FIDO U2F nebo FIDO2. FIDO U2F je starší
standard, který podporuje omezenější a méně bezpečný výběr
kryptografických metod. FIDO2 je novější standard, který podporuje mnohem
bezpečnější kryptografické metody včetně kryptografie eliptických křivek,
kryptografické metody, o níž se předpokládá, že je odolná i vůči kvantovým
počítačům (pokud a až se stanou praktickou realitou). Autentikátory FIDO2
lze navíc nastavit tak, aby měly další ochrany, například
PIN nebo biometrické ověřování (např. sken otisku prstu), což znamená, že i
když ztratíte fyzický přístup k samotnému autentikátoru, osoba, která jej
najde, se nebude moci přihlásit k vašim webům.

Pokud si chcete koupit hardwarový autentikátor, můžete na
oblíbeném tržišti, například Amazonu, vyhledat
„FIDO2“. Na výběr je široká nabídka.

Jako autentikátor můžete použít také softwarový klíč FIDO, například Krypton.

Mnoho zařízení má vestavěné ověřování kompatibilní s FIDO2:

- Windows 10 a 11 mají Windows Hello s PINem, snímačem otisků prstů,
  kamerou pro rozpoznávání obličeje nebo kombinací hardwarového klíče a PINu.
- macOS má TouchID na všech noteboocích s čipovou sadou T2 nebo na zařízeních
  založených na Apple Silicon, která používají vestavěný snímač TouchID, a také
  na všech stolních počítačích založených na Apple Silicon, které používají novou
  hliníkovou klávesnici Apple se snímačem otisků prstů.
- iOS / iPadOS má TouchID na všech zařízeních se snímačem otisků prstů a
  FaceID na všech novějších zařízeních s infračervenou kamerou pro projekci bodů
  FaceID.
- Některá zařízení Android mají snímač otisků prstů nebo kameru pro rozpoznávání
  obličeje. Ta mohou fungovat také jako autentikátory FIDO2, a to v systému
  Android 9 nebo novějším při použití prohlížeče Google Chrome alespoň.
- Mohou být dostupná i další zařízení. Například telefony Android používající
  [caBLE](https://groups.google.com/a/fidoalliance.org/g/fido-dev/c/go6GoFW27Dw/m/9flCLR5pBQAJ?pli=1)

### Prohlížeče kompatibilní s přihlášením pomocí přístupového klíče

Prakticky vzato, pokud byly váš operační systém a prohlížeč vydány
po polovině roku 2020, neměli byste mít žádný problém. Pouze některé velmi
neobvyklé prohlížeče stále nepodporují přihlášení pomocí přístupového klíče.

## Ověřování

Pro přihlášení musíte do pole Uživatelské jméno v přihlašovacím formuláři
zadat své uživatelské jméno. Heslo zadávat nemusíte, ale pokud ho za vás
zadá prohlížeč, jednoduše ho ponechte. Heslo se při odeslání formuláře
pomocí tlačítka Webové ověřování na server NEODESÍLÁ.

Z toho vyplývá, že se můžete přihlásit buď pomocí uživatelského jména a hesla,
nebo pomocí uživatelského jména a přístupového klíče.

## Jak zakázat plugin

Pokud nechcete povolit přihlášení pomocí přístupového klíče, přejděte na seznam pluginů a
ve skupině Systém vyhledejte plugin **System - Passkey (Passwordless) Login**
a zakažte jej. Nejsou k dispozici žádné parametry k nastavení.

## Požadavky na server

Aby přihlášení pomocí přístupového klíče fungovalo, musí být splněny
následující předpoklady:

- HTTPS s platným certifikátem podepsaným důvěryhodnou autoritou. Většina
  poskytovatelů hostingu umožňuje používat bezplatné certifikáty vydané
  službou Let's Encrypt. Ty s přihlášením pomocí přístupového klíče fungují
  zcela bez problémů.
- Rozšíření OpenSSL pro PHP musí být nainstalované a povolené.
- Rozšíření GMP pro PHP nebo rozšíření BCmath pro PHP musí být nainstalované
  a povolené (stačí jedno z nich).
- Knihovna Sodium by ideálně měla být povolená; umožňuje použití
  kryptografie eliptických křivek na kompatibilních autentikátorech FIDO2,
  která je, jak jsme uvedli, nejbezpečnější kryptografickou metodou.

## Často kladené otázky a řešení problémů

### Nevidím tlačítko *Přihlásit se pomocí přístupového klíče*

Nepřistupujete ke svému webu přes HTTPS. Přihlášení pomocí přístupového klíče je dostupné pouze
pro weby HTTPS s platným certifikátem. Jedná se o bezpečnostní opatření
zabudované do standardu přihlašování pomocí přístupového klíče. Plugin skutečně
kontroluje, zda je na web přistupováno přes HTTPS, pomocí třídy Uri
Joomly. Ve vzácných případech, kdy server nesprávně uvádí protokol,
se tlačítko nemusí zobrazit, přestože váš web (údajně) používá HTTPS.
Totéž platí, pokud jste upravili soubor
configuration.php a nastavili volitelný konfigurační parametr \$live_site
s předponou protokolu http:// namísto https://.

Upozorňujeme také, že moduly a komponenty třetích stran pro přihlašování, které
implementují vlastní přihlašovací formulář, tato tlačítka zatím nemusí zobrazovat.
Přidali jsme novou infrastrukturu, která je podporuje, podobně jako jsme to museli
udělat v Joomle! 3.2 pro podporu dvoufaktorového ověřování.

### Stále musím zadávat uživatelské jméno. Nemá přihlášení pomocí Passkey uživatelská jména odstranit?

Vlastně ne. Aktuální specifikace přihlášení pomocí Passkey neposkytuje správu identity. Webové prohlížeče vyžadují, abychom jim během fáze přihlašování odeslali seznam přijatelných veřejných klíčů pro přihlášení pomocí Passkey. To znamená, že k jejich načtení potřebujeme vaše uživatelské jméno.

Používání přihlášení pomocí Passkey však konečně jasně ukazuje, že uživatelská jména *nemají být považována za tajná*. Jsou považována za veřejné informace, které lze volně předávat útočníkovi, stejně jako veřejné klíče uložené v databázi webu. Jediné tajemství je uloženo přímo v autentizátoru a nikdy jej neopouští!

### Zaregistroval jsem autentizátor, ale při pokusu o přihlášení se zobrazí, že žádný nemám. Je to chyba?

Je to chyba, ale ne v samotném pluginu pro přihlášení pomocí Passkey.

Jeden nebo více pluginů na vašem webu generuje upozornění, varování nebo chyby PHP, čímž narušuje odpověď odesílanou vaším serverem. JavaScript na stránce proto nemůže analyzovat odpověď serveru a nedokáže zjistit, zda má uživatel zaregistrované nějaké autentizátory.

Přejděte do administrace svého webu, do části Systém, Globální konfigurace a nastavte Hlášení chyb na Žádné. Ve většině případů problémů způsobených jádrem a pluginy třetích stran je to dostačující. V opačném případě pomocí vývojářských nástrojů prohlížeče prozkoumejte výstup požadavku a zjistěte, co jej narušuje.

### V Safari se nezobrazuje výzva k použití mého autentizátoru

Od systému iOS 13, iPadOS 13 a macOS Catalina nebo jakékoli novější verze by k tomu již nemělo docházet.

Jedná se o chybu Safari ve starších verzích tohoto prohlížeče. Starší verze Safari podporovaly přihlášení pomocí Passkey pouze jako experimentální funkci, která ještě nebyla zcela dokončena.

### Nemohu použít biometrický senzor (TouchID, otisk prstu, Windows Hello)

Některé starší prohlížeče založené na Chromiu (s výjimkou samotného prohlížeče Google Chrome) neměly plnou podporu vestavěných autentizátorů. Při pokusu o jejich použití se zhroutily nebo přestaly reagovat. Tyto problémy byly v těchto prohlížečích opraveny přibližně v polovině roku 2020.

Pokud používáte Windows, nezapomeňte, že vaše zařízení MUSÍ mít čip Trusted Platform Module (TPM), který musí být povolen v systému BIOS. Pouhá existence biometrického senzoru kompatibilního s Windows Hello nestačí. Jde o bezpečnostní opatření obsažené v samotném standardu přihlášení pomocí Passkey: informace autentizátoru musí být zpracovávány pomocí zabezpečeného hardwaru odolného proti neoprávněným zásahům, aby se zabránilo zneužití klíče (např. malware spuštěný v počítači nemůže ukrást klíč používaný k ověřování).

Nakonec mějte na paměti, že podpora Windows Hello se stále vyvíjí a bude vydána s Joomla 4.2.

### Pokud mohu použít softwarový autentizátor, proč bych se měl obtěžovat s hardwarovým tokenem?

Základem přihlášení pomocí Passkey je naprosté utajení soukromého klíče. Zná jej pouze autentizátor a mělo by být nemožné, aby byl předán do okolního světa.

V případě hardwarového autentizátoru, ať už jde o samostatné hardwarové zařízení nebo modul TPM / Secure Enclave vestavěný do vašeho zařízení, je to dáno samotnou podstatou tohoto hardwaru.

Softwarový autentizátor vygeneruje tajný klíč a uloží jej do systému souborů. Stále však jde o běžnou softwarovou aplikaci, která běží uvnitř běžného operačního systému, ať už telefonu, nebo počítače. V důsledku toho je náchylná k několika třídám útoků, které lze použít ke skrytému odcizení informací (bezpečnostní problémy v samotném softwaru, malware využívající zranitelnosti typu Spectre v moderních procesorech atd.).

Softwarový autentizátor je tedy mnohem pohodlnější a bezpečnější než běžné heslo, ale hardwarový autentizátor nabízí nejlepší zabezpečení. Autentizátor zvolte podle svého rozpočtu a požadavků na bezpečnost.

Vzhledem k tomu, že cena klíče FIDO (kompatibilního s přihlášením pomocí Passkey) je na Amazonu nižší než 20 €, můžete hardwarový autentizátor použít ve většině praktických případů.

### Proč jsou přihlašovací údaje v databázi šifrované? Není to přehnané?

Jediné, co se ukládá do databáze, je veřejný klíč vrácený
autentizátorem při provádění atestačního ceremoniálu (což je
formální název registrace autentizátoru podle specifikace přihlášení
pomocí Passkey). Jelikož se jedná o veřejný klíč, není nutné jej
chránit před čtením. I kdyby neoprávněný uživatel dokázal tyto
informace přečíst, nemohl by se za autentizátor vydávat, například jeho
klonováním.

Pokud by však měl škodlivý uživatel přístup k zápisu pouze do
databázové tabulky `#__webauthn_credentials`, bez přístupu ke čtení
souborového systému a bez přístupu k zápisu do jakékoli jiné tabulky,
mohl by teoreticky **přidat** vlastní autentizátor, a získat tak
možnost vydávat se v systému za napadeného uživatele. Jedná se o velmi
teoretický útok, protože by také potřeboval znát identifikátor
napadeného uživatele, který je bez určitých interních znalostí samotného
webu obtížnější zjistit. Kromě toho je velmi nepravděpodobné, že by měl
přístup k zápisu pouze do této tabulky, nikoli do celé databáze (v takovém
případě by mohl vytvořit nového superuživatele). Přesto přihlašovací
údaje šifrujeme, aby bylo znemožněno provedení i tohoto zcela
teoretického útoku.

Jsme si plně vědomi toho, že pokud má uživatel přístup ke čtení
souborového systému serveru, má přístup k šifrovacímu klíči a informacím
o připojení k databázi, které jsou všechny uloženy v souboru
configuration.php. V takovém případě jste však již napadeni: útočník
může přečíst soubor configuration.php, a proto ví, jak se připojit k vaší
databázi. V takovém případě může s vaším webem dělat cokoli, včetně
odstranění všech existujících superuživatelů a vytvoření vlastního účtu
superuživatele. Proto nemá smysl se pokoušet tuto situaci řešit; byli
byste zcela kompromitováni (napadeni). Jedinou možnou záchranou jsou
pravidelné, otestované zálohy uložené mimo server.

### Nastavil(a) jsem dvoufaktorové ověřování, ale jsem přihlášen(a), aniž bych zadal(a) svůj tajný klíč. Není to nezabezpečené?

Ne, je to záměrné a navržené tímto způsobem.

Když jsme v Joomla! 3.2 přidali dvoufaktorové ověřování (TFA), mohli jste
se na web přihlásit pouze pomocí uživatelského jména a hesla. Hesla
mohou být odcizena nebo uhádnuta. TFA proto bylo jediným způsobem, jak
zajistit určitou míru zabezpečení u vysoce rizikových a cenných cílů.
To bylo v roce 2013.

Přihlášení pomocí Passkey je zcela jiné řešení ověřování, které nemá
žádný z problémů pevných hesel. Využívá silnou kryptografii a zabezpečený
hardware, díky čemuž je prakticky nemožné obejít kryptografické klíče
ověřování. Je také odolné proti phishingu, tj. nelze vás oklamat, abyste
jej použili na podvrženém webu, protože přihlašovací údaje Passkey jsou
spojeny s přesným názvem domény, pro který byly vydány
(ano, pokud pro svůj web používáte více domén nebo jej přesunete na
jinou doménu, budete muset znovu zaregistrovat všechny své
autentizátory pro přihlášení pomocí Passkey – chápete to správně!). Díky
tomu je ověřování pomocí přihlášení Passkey neuvěřitelně bezpečné a
nahrazuje důvody, kvůli kterým bylo nutné TFA. To znamená, že pokud se
úspěšně ověříte pomocí přihlášení Passkey, tajný klíč TFA nemusí být –
a proto také není – vůbec kontrolován.

V ideálním světě byste se na svůj web mohli přihlásit pouze pomocí
přihlášení Passkey. Na této funkci pracujeme a možná ji nebudete chtít
povolit; koneckonců, pokud se změní název vaší domény nebo ztratíte
přístup ke všem svým autentizátorům pro přihlášení pomocí Passkey či je
resetujete, zablokovali byste si přístup na svůj web. Proto byste stále
měli povolit TFA na svém uživatelském účtu s ohledem na to, že přihlášení
pomocí hesla lze stále použít jako záložní způsob přihlášení na váš web
a musí být chráněno před známými útoky proti pevným heslům.

### Nestačí TFA? Proč potřebujeme přihlašování pomocí passkey?

Samotné TFA je ve většině případů dostačující, ale má dva problémy.

Zaprvé nabízí poněkud nepraktické uživatelské prostředí. Spolu s uživatelským
jménem a heslem musíte zadávat neustále se měnící tajný klíč. Většina lidí
používá TOTP (šestimístný PIN, který se mění každých 30 sekund), což zpomaluje
přihlašování a uživatele to často frustruje. Použití klíče YubiKey je mnohem
rychlejší, ale také dražší a při více než několika uživatelích webu
komplikovanější na nasazení. Při každodenním používání ke generování
jednorázových hesel má YubiKey také očekávanou životnost přibližně 2 roky
(dojde mu paměť pro jednorázový zápis, kterou používá ke sledování podpisů,
jež vydal).

Zadruhé, pokud používáte TOTP, stále jste vystaveni bezpečnostním problémům,
jako jsou keyloggery, phishing a možnost odcizení tajného klíče používaného
ke generování TOTP. Navíc při jednom milionu možností a třiceti sekundách
na jejich vyzkoušení je představitelné, že útočník bude mít štěstí, protože
Joomla nezamyká váš účet ani jinak neomezuje počet neúspěšných pokusů
o přihlášení. Ačkoli by bylo možné tyto ochrany implementovat, samotná
implementace by mohla být zneužita k vytvoření situace typu DoS, při níž
legitimní uživatel ztratí přístup ke svému webu, zatímco útočník do něj
proniká. Jde o případ, kdy je léčba horší než nemoc.

Přihlašování pomocí passkey výrazně zlepšuje uživatelské prostředí. Hlavní
prohlížeče přihlašování pomocí passkey přijaly a nabízejí přesvědčivé
uživatelské prostředí, které uživatele úspěšně vede k používání
autentikátorů. Přihlašování pomocí passkey je pohodlnější i ve srovnání
s funkcí automatického vyplňování správce hesel. V posledních verzích
mobilních operačních systémů se i tato zkušenost, zpočátku poněkud matoucí,
rychle stává jednodušší než kdy byla hesla a TFA.

V oblasti bezpečnosti přihlašování pomocí passkey skutečně exceluje. Díky
použití zabezpečeného hardwaru a důkladnému ověřování doménového jména webu
je prakticky imunní vůči keyloggerům, phishingu a podvržení klíče. Má dokonce
vestavěnou ochranu proti klonování klíčů. Ano, svůj hardware stále můžete
ztratit — autentikátory FIDO2, ať už externí zařízení, nebo vestavěné,
však lze uzamknout pomocí PINu nebo biometrie. Celkově je používání
přihlašování pomocí passkey s autentikátory FIDO2 odolnější vůči krádeži
a ztrátě než klíče od domu nebo auta.

## Poznámky pro vývojáře

### Další tlačítka pro přihlášení

Modul pluginu a com_users nyní používají událost onUserLoginButtons,
definovanou a volanou v
`Joomla\CMS\Helper\AuthenticationHelper::getLoginButtons`, k získání
definic dalších tlačítek, která je třeba umístit za běžné tlačítko
pro přihlášení.

Všichni vývojáři implementující modul pro přihlášení nebo obecněji
přihlašovací formulář by také měli používat veřejnou statickou metodu
`Joomla\CMS\Helper\AuthenticationHelper::getLoginButtons`
k získání uvedených definic a vykreslení těchto tlačítek, aby byl jejich
software plně kompatibilní s Joomlou 4.

Vývojáři, kteří chtějí implementovat vlastní tlačítka, by se měli podívat,
jak tuto funkcionalitu implementuje systémový plugin pro přihlašování
pomocí passkey. Tato tlačítka lze použít k implementaci služeb jednotného
přihlašování třetích stran nebo dokonce k přihlašování pomocí služeb
identity třetích stran, například těch, které nabízejí oblíbené sociální
sítě (Facebook, Google, Twitter, GitHub atd.).

Tato změna nemá nepříznivý dopad na zpětnou kompatibilitu. Moduly
a přihlašovací formuláře třetích stran budou nadále fungovat normálně,
i když neimplementují funkci dalších tlačítek pro přihlášení, s významným
vynecháním integrací poskytovaných touto funkcí, jako je samotná webová
autentizace. Jinými slovy, nepřestanou fungovat (což by bylo porušením
zpětné kompatibility), ale nebudou obsahovat všechny funkce.

### Povolení com_ajax na přihlašovací stránce administrace

Přihlašovací stránka administrace přidává com_ajax na seznam povolených
komponent v aplikaci AdministratorApplication, takže ji lze použít
ke zpracování požadavků hostujících uživatelů.

Tato změna nezpůsobuje žádné problémy se zpětnou kompatibilitou, pokud
vývojáři používají rozumné postupy a nepředpokládají, že volání z com_ajax
v administraci je důkazem, že je uživatel do administrace přihlášen.
To by byl špatný bezpečnostní postup. Správným postupem je použít objekt
User systému Joomla ke zjištění, zda jde o hostujícího uživatele, a pokud
ne, zda má uživatel oprávnění potřebné k provedení akce vyžádané
prostřednictvím com_ajax. Jinými slovy, pokud tato změna rozbila váš kód,
váš kód byl již předtím chybný a stejně bylo nutné jej přepracovat.

## Další informace

Počáteční dokumentace této funkce se nachází v pull requestu na adrese
[PR #28094](https://github.com/joomla/joomla-cms/pull/28094)

*Přeložil openai.com*