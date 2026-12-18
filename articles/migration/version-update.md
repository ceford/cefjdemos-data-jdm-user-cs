<!--
{
    "source": "https://docs.joomla.org/J4.x:Updating_from_an_existing_version",
    "title": "Aktualizace verze",
    "description": " ",
    "author": ""
}
-->

## Úvod

**Pamatujte: Před aktualizací vždy zálohujte svůj web.**

Doporučeným způsobem aktualizace instalací Joomla! je použití *Komponenty
aktualizace Joomla*.

Standardní instalace Joomla 4 a novějších verzí po přihlášení obsahuje na
domovském ovládacím panelu užitečný panel s oznámeními. Na první pohled tak
uvidíte, zda je k dispozici aktualizace, a také číslo verze.

Zpráva o aktualizaci zobrazená v panelu oznámení závisí na nastavení
*Aktualizačního kanálu* na stránce *Aktualizace Joomla: Možnosti* a aktuální
*Minor* verzi. Pokud je **Aktualizační kanál** nastaven na **Výchozí**, zobrazí
se oznámení o aktualizacích v rámci aktuální *Major* verze. Pokud parametr
nastavíte na *Joomla Next*, můžete aktualizovat na nejnovější aktuální verzi a
poté vybrat tlačítko **Zkontrolovat aktualizace**, abyste zjistili, zda je
k dispozici další *Major* verze.

Přestože vás Joomla upozorní, když je k dispozici aktualizace, samotnou
aktualizaci musíte provést vy. Jedná se o jednoduchý proces, který by měl být
proveden co nejdříve, aby byl web stále aktuální.

## Přístup ke komponentě aktualizace

Pokud je na domovském ovládacím panelu zobrazen panel s oznámeními, vyberte
tlačítko **x.y.z Available - Update Now!** a přejděte ke komponentě aktualizace.

![oznámení aktualizace Joomla na domovském ovládacím panelu](../../../en/images/migration/version-update/01-version-update-notification-home-dashboard.png)

Případně můžete ke komponentě aktualizace přejít z nabídky administrátora tak,
že vyberete **Systém** a následně přejdete na **Ovládací panel systému**.

![oznámení aktualizace Joomla na ovládacím panelu systému](../../../en/images/migration/version-update/02-version-update-notification-system-dashboard.png)

Ovládací panel systému obsahuje *panel aktualizací*, který zahrnuje odkaz Joomla
zobrazující číslo dostupné aktualizace. Výběrem odkazu **Joomla**
přejdete ke komponentě aktualizace.

## Provedení aktualizace

Joomla! 4 a 5 poskytují kontrolu před aktualizací pro aktualizace minor verzí.
Toto zobrazení komponenty Aktualizace Joomla zobrazuje v seznamu technické
specifikace serveru, na kterém se web nachází, a jádro i rozšíření třetích stran,
která používají aktualizační server.

**Poznámka:** Obrazovka *Kontrola před aktualizací* se nezobrazí, pokud web
používá aktuální **Minor** verzi.

![kontrola Joomla před aktualizací](../../../en/images/migration/version-update/03-version-update-pre-update-check.png)

Věnujte pečlivou pozornost výsledkům kontroly a před aktualizací podnikněte
kroky k nápravě všech zvýrazněných problémů. Před aktualizací Joomly může být
nutné nekompatibilní rozšíření aktualizovat, zakázat nebo odinstalovat.

Není neobvyklé, že se u *doporučených nastavení* zobrazí varování, protože
často závisí na konkrétním serveru a hostingu. Pravděpodobně se zobrazovala už
při instalaci Joomly a s největší pravděpodobností nezabrání dokončení
aktualizace.

*Nezapomeňte, že pokud jste tak ještě neučinili, důrazně se doporučuje provést
zálohu!*

Pod tlačítkem aktualizace se nachází odkaz. Ve většině případů můžete tento
odkaz ignorovat. Nabízí možnost ručně nahrát soubory aktualizace, pokud je váš
server za firewallem nebo se z jiného důvodu nemůže spojit s aktualizačními
servery Joomla.

Po kontrole před aktualizací a ověření, že je vše v pořádku, vyberte
**Aktualizovat**.

### Potvrzení aktualizace

![stránka spuštění aktualizace](../../../en/images/migration/version-update/04-version-update-start-update.png)

Zaškrtněte políčko potvrzující, že jste vytvořili zálohu a ověřili kompatibilitu
rozšíření, a poté klikněte na **Spustit aktualizaci**.

### Průběh aktualizace

![stránka průběhu aktualizace](../../../en/images/migration/version-update/05-version-update-progress.png)

Po zahájení aktualizace se zobrazí ukazatel průběhu, zatímco budou aktualizovány
soubory Joomla.

### Dokončení

![stránka dokončení aktualizace](../../../en/images/migration/version-update/06-version-update-completion.png)

Jakmile ukazatel průběhu dosáhne 100 %, systémová zpráva potvrdí, že váš web
byl aktualizován, a zobrazí číslo verze. Číslo verze se také aktualizuje
v horní liště vedle názvu webu.

Klikněte na tlačítko **Zpět** a vrátíte se ke komponentě Aktualizace Joomla,
kde můžete znovu zkontrolovat dostupné aktualizace.

## Kontroly po aktualizaci

Po dokončení aktualizace byste měli provést několik kontrol, abyste se ujistili,
že vše proběhlo podle očekávání, že nejsou přítomny žádné chyby a že nedošlo
ke změnám vyžadujícím další kroky.

### Kontrola frontendu

Přejděte na frontend webu a zkontrolujte, zda funguje a zobrazuje se stejně jako
před aktualizací. Pomocí kombinace kláves *Shift + Načíst znovu* vynuťte
v prohlížeči opětovné načtení případných změn šablon stylů a skriptů.

### Kontroly systému

V nabídce postranního panelu vyberte **Systém**. Tím se zobrazí řídicí panel systému.
Získáte tak přehled o aktuálním stavu svého webu Joomla.

![řídicí panel systému po aktualizaci](../../../en/images/migration/version-update/07-version-update-after-update.png)

V tomto příkladu vidíme, že od aktualizace vyžadují pozornost dvě položky.
Jsou označeny štítkem, který obsahuje číslo. Číslo označuje, kolik položek
vyžaduje pozornost. Kliknutím na každou z nich je můžete opravit.

**Poznámka:** Řídicí panel systému provádí kontrolu při každém načtení stránky.
Mějte na paměti, že to může ovlivnit nastavení mezipaměti prohlížeče.
Při kontrole je vhodné vymazat mezipaměť prohlížeče pomocí
*Shift + Načíst znovu*.

### Kontrola databáze

Přejděte na **Systém → Údržba → Databáze**. Pokud je vaše databáze aktuální,
měla by se zobrazit obrazovka podobná té níže:

![kontrola databáze po aktualizaci bez problémů](../../../en/images/migration/version-update/08-version-update-after-update-database-check-no-problems.png)

Pokud vaše databáze není aktuální, zobrazí se obrazovka se seznamem nalezených
problémů, podobná té níže:

![kontrola databáze po aktualizaci s problémy](../../../en/images/migration/version-update/09-version-update-after-update-database-check-problems.png)

V takovém případě vyberte *Název* problematického rozšíření a poté na panelu
nástrojů klikněte na tlačítko Aktualizovat strukturu. Joomla aktualizuje vaši
databázi, aby opravila uvedené problémy, a poté obrazovku znovu zobrazí. Pokud
byla oprava úspěšná, bude na obrazovce uvedeno, že databáze je aktuální.

**Poznámka:** Pokud některé chyby stále přetrvávají, zkontrolujte, zda jsou
zaškrtnuty všechny databázové tabulky.

## Vyhledávání rozšíření systému

V některých případech jsou při aktualizaci na novou verzi Joomla přidána nová
základní rozšíření. Pokud se při aktualizaci databáze vyskytly problémy,
nemusela být tato rozšíření správně nainstalována. Chcete-li to ověřit,
přejděte na **Systém → Objevování**. Poté na panelu nástrojů vyberte ikonu
Objevování. Obrazovka by měla vypadat následovně:

![obrazovka Objevování bez rozšíření k instalaci](../../../en/images/migration/version-update/10-version-update-after-update-discover.png)

Pokud tomu tak je, víte, že všechna nová rozšíření přidaná během aktualizace
byla v databázi správně nainstalována.

Pokud existují nenainstalovaná rozšíření, zobrazí se podobná obrazovka:

![obrazovka Objevování s nalezenými rozšířeními k instalaci](../../../en/images/migration/version-update/11-version-update-after-update-discover-found.png)

V takovém případě zaškrtněte políčka a klikněte na ikonu Instalovat
na panelu nástrojů. Joomla nainstaluje rozšíření a poté zobrazí obrazovku
bez nalezených rozšíření. V tomto okamžiku jsou nová rozšíření nainstalována
v databázi.

## Řešení problémů

Pokud máte před aktualizací, během ní nebo po ní jakékoli otázky, problémy
nebo chyby, položte je na fóru
[forum Migrace a aktualizace na Joomla! 4.x](https://forum.joomla.org/viewforum.php?f=812).

Pokud se během procesu aktualizace vyskytnou problémy nebo chyby, zde je několik
tipů.

- Vymažte mezipaměť prohlížeče. Po aktualizaci mohlo dojít ke změnám CSS nebo
  JavaScriptu, které bude nutné ve webovém prohlížeči znovu načíst.
- Pokud se po aktualizaci zobrazí chybové zprávy databáze, zkontrolujte odkaz
  **Systém → panel Údržba → Databáze**. V některých případech může chyba
  databáze zabránit spuštění všech aktualizací databáze. V takovém případě je
  můžete spustit z odkazu Databáze a poté pomocí metody
  **Systém → Instalace → Objevování** vyhledat a nainstalovat nová rozšíření.
- Proces aktualizace vytvoří soubor protokolu s názvem
  administrator/logs/joomla_update.php nebo do něj přidá záznamy. Tento soubor
  můžete otevřít v textovém editoru a zobrazit si zaznamenané kroky v protokolu.
  Zobrazí hlavní kroky (stažení archivu zip, instalaci, spuštění příkazů SQL,
  úklid), například takto:

```
2024-04-17T09:13:16+00:00    INFO 127.0.0.1    update    Update started by user Jimmy (139). Old version is 5.0.3.
2024-04-17T09:13:18+00:00    INFO 127.0.0.1    update    Downloading update file from ...
2024-04-17T09:13:28+00:00    INFO 127.0.0.1    update    File Joomla_5.1.0-Stable-Update_Package.zip downloaded.
2024-04-17T09:13:28+00:00    INFO 127.0.0.1    update    Starting installation of new version.
2024-04-17T09:13:40+00:00    INFO 127.0.0.1    update    Finalising installation.
2024-04-17T09:13:40+00:00    INFO 127.0.0.1    update    Start of SQL updates.
2024-04-17T09:13:40+00:00    INFO 127.0.0.1    update    The current database version (schema) is 5.0.0-2023-09-11.
... Lots of individual SQL queries
2024-04-17T09:13:41+00:00    INFO 127.0.0.1    update    End of SQL updates.
2024-04-17T09:13:41+00:00    INFO 127.0.0.1    update    Uninstalling extensions
2024-04-17T09:13:41+00:00    INFO 127.0.0.1    update    Deleting removed files and folders.
2024-04-17T09:13:44+00:00    INFO 127.0.0.1    update    Cleaning up after installation.
2024-04-17T09:13:44+00:00    INFO 127.0.0.1    update    Update to version 5.1.0 is complete.
```

*Přeložil openai.com*