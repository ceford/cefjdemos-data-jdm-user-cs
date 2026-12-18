<!--
{
    "source": "https://docs.joomla.org/https:",
    "title": "Laragon pro Windows",
    "description": " ",
    "author": ""
}
-->

## Nastavení místního prostředí Joomla pomocí Laragonu

Laragon je odlehčený nástroj pro Windows, který v rámci jediné jednoduché
instalace zajišťuje Apache, MySQL a PHP. Žádné konfigurační soubory, žádné
ruční nastavování – stačí stáhnout, spustit a začít vytvářet/testovat
Joomlu. Přečtěte si o tomto nástroji v časopise Joomla Community Magazine:
[Laragon: The Effortless, High-Performance
AMP Server for Windows](https://magazine.joomla.org/all-issues/october-2025/laragon-the-effortless,-high-performance-amp-server-for-windows).

Tato příručka vás provede od úplného začátku až k funkčnímu místnímu webu
Joomla a také se věnuje drobné zvláštnosti uživatelského rozhraní v nejnovější
verzi, kterou lze po pochopení její příčiny snadno opravit.

### Stažení a instalace Laragonu

Začněte tím, že navštívíte oficiální [stránku pro stažení
Laragonu](https://laragon.org/download). Stáhněte si plnou verzi Laragonu
(v současnosti v8.6.1), protože obsahuje vše, co potřebujete (například Apache,
MySQL a nejnovější verze PHP), hned po instalaci.
Případně si můžete [instalační program](https://github.com/leokhoa/laragon/releases/download/8.6.1/laragon-wamp.exe) stáhnout přímo.

Po stažení souboru `.exe` zahajte instalaci dvojitým kliknutím.

**Poznámka k programu Windows Defender:** Protože je Laragon výkonný nástroj pro
vývojáře, může Windows Defender SmartScreen zabránit jeho spuštění a zobrazit
modrou varovnou obrazovku. Je to normální – jednoduše klikněte na **Další
informace** a poté na tlačítko **Přesto spustit**, které se zobrazí dole.

![varování Windows při instalaci Laragonu](../../../en/images/hosting-local/laragon-setup-windows/01-laragon-setup-windows-protected-warning.png)

Proklikejte se průvodcem instalací. Výchozí nastavení jsou zcela v pořádku,
ale věnujte pozornost těmto dvěma důležitým detailům:

1.  **Umístění instalace:** Ponechte instalační složku jako
    `C:\laragon`. Instalace hluboko uvnitř složek `Program Files` nebo
    `Documents` může později někdy způsobit problémy s oprávněními.
2.  **Možnosti instalace:** Ujistěte se, že je zaškrtnuto políčko
    **Automatické virtuální hostitele**. Tato funkce zajistí vašemu místnímu
    webu Joomla přehlednou adresu (například `http://myjoomla.test`) namísto
    surové IP adresy.

![možnosti instalace Laragonu](../../../en/images/hosting-local/laragon-setup-windows/02-laragon-setup-options.jpg)

Po dokončení instalace restartujte počítač. (Průvodce instalací vás
k tomu vyzve)

### Spuštění serveru a oprávnění brány firewall

Otevřete Laragon z nabídky Start a klikněte na tlačítko **Spustit vše**.

Protože místní server spouštíte poprvé, musí systém Windows ověřit, zda je
bezpečný. Zobrazí se výzvy brány Windows Defender Firewall s žádostí o
přístup k síti pro služby jako **Apache HTTP
Server**, **MySQL** a **Mailpit**.

- U každé z těchto výzev jednoduše klikněte na **Povolit přístup**.

Po povolení Laragon spustí vaše místní prostředí. Poznáte, že vše funguje,
když se v okně Laragonu zobrazí čísla portů Apache a MySQL.

### Zvláštnost „Již spuštěno“ (a jak ji opravit)

Po dokončení práce můžete kliknutím na „Zastavit vše“ vypnout Apache
a MySQL a poté kliknutím na „X“ v pravém horním rohu zavřít okno Laragonu.

A zde je ona zvláštnost: kliknutím na „X“ se Laragon úplně nevypne.
Nadále tiše běží na pozadí. Pokud se pokusíte znovu otevřít aplikaci Laragon
z nabídky Start nebo z plochy, zobrazí se v pravém dolním rohu obrazovky
žluté upozornění s textem:
**„Laragon je již spuštěn!“**

![upozornění Laragonu, že je již spuštěn](../../../en/images/hosting-local/laragon-setup-windows/03-laragon-setup-already-running-notice.png)

**Záludnost:** Pokud kliknete na „X“ v tomto malém žlutém upozornění a zavřete
jej, hlavní okno Laragonu také zmizí a vy zcela ztratíte přístup k ovládacímu
panelu. (Poznámka: Občas se také může zobrazit vyskakovací okno s licencí,
které způsobí zamrznutí rozhraní podobným způsobem.)

**Řešení:** Pokud vaše rozhraní zmizí nebo zamrzne, stačí vynutit ukončení
procesu na pozadí a začít znovu. Je to velmi jednoduché:

1.  Stisknutím kláves `Ctrl + Shift + Esc` na klávesnici otevřete **Správce
    úloh Windows**.
2.  V seznamu spuštěných procesů vyhledejte **Laragon**.
3.  Klikněte na něj pravým tlačítkem a vyberte **Ukončit úlohu**.

A je to! Úspěšně jste ukončili zaseknutý proces na pozadí. Nyní můžete
otevřít Laragon z nabídky Start a ten se bez problémů načte, takže můžete
kliknout na „Spustit vše“ bez jakýchkoli chyb.

### Řešení licenčních vyskakovacích oken (obrazovek s připomínkami)

Laragon lze používat zdarma pro nekomerční vývoj a testování
bez zakoupení licence. Po určité době používání aplikace se však
pravděpodobně setkáte s výzvou „License Key“, která vás vybízí
k podpoře projektu.

Protože používáte bezplatnou verzi, můžete tyto obrazovky jednoduše
zavřít, ale je třeba počítat s konkrétní posloupností:

1.  Nad rozhraním Laragonu se zobrazí hlavní okno **License Key**. Klikněte
    na text **Close** nebo na „X“.<br>
    ![okno licenčního klíče nastavení laragonu](../../../en/images/hosting-local/laragon-setup-windows/04-laragon-setup-license-key-window.png)

2.  Ihned po jeho zavření se zobrazí druhé vyskakovací okno
    **Warning**, které vás upozorní, že Laragon běží bez licence.
    Klikněte na **OK** nebo na „X“.<br>
    ![varování nastavení laragonu o chybějící licenci](../../../en/images/hosting-local/laragon-setup-windows/05-laragon-setup-no-license-warning.png)

3.  Po zavření tohoto druhého varování může Laragon automaticky otevřít
    váš webový prohlížeč a přesměrovat vás na adresu `https://laragon.org/key`.
    Tuto kartu prohlížeče můžete jednoduše zavřít.
4.  Když se vrátíte do rozhraní Laragonu a kliknete na **Start All**, abyste
    server znovu spustili, možná budete muset těmito dvěma stejnými
    vyskakovacími okny znovu projít.

Po jejich druhém zavření vyskakovací okna zmizí a Laragon můžete zcela
bez omezení používat!

*(Poznámka: Pokud rozhraní Laragonu během těchto vyskakovacích oken
zamrzne a nebude možné na něj klikat, vzpomeňte si na trik se Správcem
úloh `Ctrl + Shift + Esc` z předchozího kroku, ukončete proces na pozadí
a začněte znovu.)*

### Vytvoření databáze pro Joomla

Před instalací Joomly potřebujete prázdnou databázi pro uložení jejích dat.
Laragon obsahuje vestavěný správce databází s názvem HeidiSQL, takže
vše, co potřebujete, už máte k dispozici.

1.  Ujistěte se, že služby Laragonu běží (klikněte na **Start All**).
2.  V hlavním rozhraní Laragonu klikněte na tlačítko **Database**.
3.  Otevře se okno Správce relací. Laragon za vás automaticky vyplní
    výchozí místní přihlašovací údaje (Uživatel: `root`, Heslo:
    *\[ponechte prázdné\]*).
4.  Dole klikněte na tlačítko **Open**.<br>    
    **Řešení potíží: Chyba „Access denied for user 'root'@'localhost'“
    : ** Pokud kliknete na tlačítko **Open** a okamžitě se zobrazí chyba
    oznamující neúspěšné připojení, nemusíte se obávat! Obvykle to znamená,
    že na pozadí běží jiný program MySQL (například XAMPP nebo MySQL
    Workbench), který blokuje přístup Laragonu k databázovému portu
    (port 3306).<br>
    ![řešení potíží s přístupem v nastavení laragonu](../../../en/images/hosting-local/laragon-setup-windows/06-laragon-setup-troubleshooting.jpg)

    **Řešení:**
    1.  Stiskněte klávesu Windows, zadejte **Services** a stiskněte Enter.
    2.  Projděte seznam a najděte **MySQL**, **MySQL80** nebo **MariaDB**.
    3.  Klikněte pravým tlačítkem na spuštěnou službu a vyberte **Stop**.
    4.  Vraťte se do Laragonu, klikněte na **Stop All**, poté na
        **Start All** a zkuste znovu kliknout na **Open** ve Správci relací.
        Připojení by nyní mělo proběhnout bez chyby.
5.  Po úspěšném připojení a otevření správce databází HeidiSQL se podívejte
    do sloupce vlevo. Klikněte pravým tlačítkem na název serveru (obvykle
    označený jako `Laragon.MySQL` nebo `127.0.0.1`).
6.  Umístěte kurzor na **Create new** a vyberte **Database**.
7.  Zobrazí se malé dialogové okno. Do pole „Name“ zadejte jednoduchý název
    databáze (například: `joomla_dev`). Rozbalovací nabídku
    „Collation“ můžete ponechat ve výchozím nastavení.
8.  Klikněte na **OK**.

Nová databáze se zobrazí v seznamu vlevo. To je vše! Nyní můžete okno
správce databází úplně zavřít.

### Získání souborů Joomla

Nyní, když jsou váš server a databáze připravené, je čas umístit soubory
Joomla na správné místo. Způsob, jakým to provedete, zcela závisí na tom,
čeho chcete s tímto lokálním nastavením dosáhnout:

**Metoda 1: Pro vytvoření standardního webu** Pokud chcete pouze vytvořit
web nebo testovat rozšíření, potřebujete standardní stabilní vydání.

- Přejděte na oficiální [stránku pro stažení Joomly](https://downloads.joomla.org) 
  a stáhněte si nejnovější soubor `.zip` **Full Package**.

**Metoda 2: Pro testování komunitních PR (testování oprav)** Pokud je vaším
cílem pomoci komunitě testováním oprav a požadavků Pull Request, potřebujete
předpřipravený balíček obsahující aktuálně nejnovější kód.

- **Nightly Build:** Stáhněte si nejnovější soubor `.zip` Nightly Build ze
  stránky [Nightly Builds](https://developer.joomla.org/nightly-builds.html).
  Tyto balíčky se generují každou noc a jsou ideální pro použití s komponentou
  Joomla Patch Tester.
- **Předpřipravený balíček PR:** Pokud na GitHubu testujete konkrétní PR,
  přejděte na konec stránky PR, klikněte na **Show all checks** a vyhledejte
  odkaz **Download Prebuilt packages**.
  ![odkaz na předpřipravený balíček v nastavení Laragonu](../../../en/images/hosting-local/laragon-setup-windows/07-laragon-setup-prebuilt-package-link.png)

**Metoda 3: Pro přispívání kódu jádra** Pokud plánujete psát kód a
odesílat vlastní požadavky Pull Request, potřebujete nezpracovaný,
zkompilovaný kód zdrojů.

- Naklonujte [úložiště Joomla CMS na GitHubu](https://github.com/joomla/joomla-cms)
  přímo do prostředí Laragon pomocí Gitu.
- *Důležité:* Nezpracovaný klon z GitHubu nebude fungovat ihned po
  stažení – musíte otevřít Terminál Laragonu a ve své složce spustit
  `composer install` a `npm ci`, aby se sestavily závislosti PHP a
  prostředky CSS/JS. (Protože jste nainstalovali plnou verzi Laragonu,
  Composer a NPM jsou ve vašem systému již nainstalované).

### **Umístění souborů v Laragonu:**

Bez ohledu na to, kterou metodu jste zvolili, je spuštění souborů v Laragonu
naprosto stejný proces:

1.  Otevřete rozhraní Laragonu a klikněte na tlačítko **Root**. Tím se
    automaticky otevře složka `C:\laragon\www` ve vašem počítači.
2.  V této složce `www` vytvořte novou složku pro svůj projekt. Název složky
    ponechte jednoduchý, malými písmeny a bez mezer (například:
    `joomla_dev` nebo `joomla_pr_test`).
3.  Umístěte soubory Joomla do této nové složky. (Pokud jste v metodě 1
    nebo 2 stáhli soubor `.zip`, rozbalte celý jeho obsah přímo do této
    složky. Pokud v metodě 3 používáte Git, naklonujte úložiště do této
    složky).
4.  Protože jste během instalace povolili možnost „Auto virtual hosts“,
    Laragon automaticky použije název vaší složky k vytvoření místní webové
    adresy. Složka s názvem `joomla_dev` tak bude ve vašem prohlížeči
    dostupná na adrese `http://joomla_dev.test`.
    <br>
    **Tip: Udržujte prostředí přehledná:** Je dobré vytvořit různé složky
    pro různé verze Joomly nebo konkrétní testy PR (např. jednu složku
    s názvem `joomla5_stable` a další s názvem
    `joomla4_dev`). Laragon je bez problémů spustí všechny souběžně s
    vlastními čistými adresami `.test`, takže se váš kód a databáze
    nepomíchají!
    <br>
    ![složky projektů v nastavení Laragonu](../../../en/images/hosting-local/laragon-setup-windows/08-laragon-setup-project-folders.png)

## Spuštění instalačního programu Joomla

Máte databázi a soubory Joomla jsou umístěné v nové složce
(například `C:\laragon\www\joomla_dev`). Nyní je čas Joomlu skutečně
nainstalovat!

**Klíčový krok: Znovu načtěte Apache!** Pokud Laragon již běžel v době,
kdy jste vytvořili novou složku projektu, Laragon zatím neví, že tato
složka existuje.

- Otevřete rozhraní Laragonu.

- Vpravo nahoře klikněte na **„Reload“**. *(Laragon tím přinutíte prohledat
  složku `www` a vytvořit novou adresu `http://joomla_dev.test`.)*

**Dokončení nastavení:**

1.  Otevřete webový prohlížeč a zadejte automaticky vytvořenou URL svého
    projektu (např. `http://joomla_dev.test`).
2.  Okamžitě byste měli uvidět stránku webového instalačního programu Joomla.
3.  Zvolte jazyk a zadejte název svého webu Joomla.
4.  Nastavte svůj účet Super User (zapamatujte si tyto přihlašovací údaje,
    budete je potřebovat pro přístup do administrátorského panelu Joomla!).
5.  Na obrazovce **Konfigurace databáze** zadejte přihlašovací údaje k
    databázi Laragon, kterou jste dříve vytvořili:
    - **Typ databáze:** `MySQLi` (výchozí)
    - **Název hostitele:** `localhost`
    - **Uživatelské jméno:** `root`
    - **Heslo:** *\[Ponechte toto pole zcela prázdné\]*
    - **Název databáze:** Přesný název, který jste dříve zadali v HeidiSQL
      (např. `joomla_dev`).
    ![nastavení databáze instalačního programu Joomla v Laragonu](../../../en/images/hosting-local/laragon-setup-windows/09-laragon-setup-joomla-installer-database.png)

6.  Klikněte na **Install Joomla.**

Po dokončení indikátoru průběhu se zobrazí zpráva o úspěšném dokončení –
nyní můžete kliknout na **Open Site** a zobrazit svůj živý lokální web nebo
na **Open Administrator** a přihlásit se do administrace Joomla.

To je vše – váš lokální web Joomla je nyní spuštěný a připravený k použití.

*Přeloženo službou openai.com*