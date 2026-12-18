<!--
{
    "source": "https://docs.joomla.org/How_do_Windows_file_permissions_work%3F",
    "title": "Opr\u00e1vn\u011bn\u00ed k soubor\u016fm syst\u00e9mu Windows",
    "description": " ",
    "author": ""
}
-->

## Úvod

Pro ty z vás, kteří své weby Joomla!
vyvíjejí nebo provozují v prostředí Windows, je někdy obtížné
získat relevantní informace týkající se oprávnění. Bohužel je
skutečností, že většina webových služeb je poskytována v prostředí Unixu
a že Unix je v tomto prostředí poměrně dobře zdokumentován. Doufejme, že
následující informace pomohou objasnit případné nejasnosti a poskytnou
také určité vodítko.

### Přehled webových serverů systému Windows

Nejprve proberme rozdíly mezi servery. Obecně se zdá, že většina
uživatelů systému Windows používá buď Apache(Win32), nebo Microsoft IIS.
Tyto dva webové servery fungují velmi odlišně a využívají poněkud
odlišné modely poskytování. Apache(Win32) obvykle běží na hostitelském
počítači jako uživatel, pod kterým byl nainstalován, zatímco IIS se
instaluje pod konkrétním uživatelem, ale běží pod nově nainstalovaným
uživatelem *IUSR_*.

### Výchozí oprávnění

Ve výchozím nastavení Unix obvykle poskytuje úplný přístup k souborům a
adresářům pouze *vlastnícímu* uživateli, zatímco Windows ve výchozím
nastavení také přiřadí skupině *Everyone* úplná oprávnění. První věc,
kterou každý dobrý správce systému Windows udělá, je odebrání práv
skupiny *Everyone* za účelem zvýšení zabezpečení. Pro testování na
lokálním počítači to pravděpodobně není nutné, ale vysvětluje to, proč
pokud skupinu *Everyone* neodeberete a spustíte nějaký skript pro kontrolu
oprávnění nebo kontrolu před instalací Joomla!, budete mít celkově úplná
oprávnění *číst, zapisovat a spouštět*, protože získáváte práva skupiny
*Everyone*.

### Microsoft Internet Information Server (IIS)

IIS se dodává ve dvou hlavních variantách, PWS (Personal WebServer) a IIS
(Internet Information Server). V podstatě se jedná o stejnou
aplikaci. PWS je pouze zjednodušená verze IIS určená pro desktopová
prostředí, zatímco IIS je navržen pro serverová prostředí. PWS
omezuje uživatele na jeden hlavní web, takže instalace aplikací budou
obvykle umístěny v podadresářích hlavního webu. IIS naproti tomu
poskytuje funkce pro provoz virtuálních hostitelů z těchto adresářů,
čímž umožňuje provoz více webů.

Vzhledem k odlišným funkčním omezením PWS neobsahuje
*Průvodce oprávněními*, protože se předpokládá, že není potřeba. Server
PWS bude používat pouze jeden uživatel. V IIS bude server používat více
uživatelů, a proto je nutné nastavit odlišná oprávnění.

Po odebrání účtu *Everyone* zůstanou systému Windows IIS pro adresáře
webového serveru oprávnění nejvyšší úrovně účtu *IUSR_*. Kontrola
oprávnění by nyní měla přinést jiné výsledky. Pouze účet *IUSR_* má úplná
oprávnění a ostatní uživatelé by měli získat buď oprávnění *pouze ke
čtení*, nebo žádná práva. Práva jsou určena podle toho, kterým dalším
uživatelům byla ručně přiřazena která práva k adresářům IIS.

### Přiřazování oprávnění

Přiřazování oprávnění v systému Windows je poměrně jednoduché, ale
někdy může být trochu matoucí. Klikněte pravým tlačítkem na příslušnou
složku nebo soubor. Výběrem možnosti *Vlastnosti* nebo *Sdílení a
zabezpečení* otevřete podokno správy zabezpečení systému Windows. Výběrem
(jedním kliknutím) libovolného uvedeného uživatelského jména zobrazíte
v dolní polovině podokna práva, která daný uživatel má. Některá práva
mohou být *zašedlá*. Nejsou dostupná buď proto, že aktuální uživatel
(pod kterým jste přihlášeni) nemá dostatečně vysoká oprávnění k jejich
změně, nebo jsou zděděna z nadřazeného adresáře a nastavena tak, aby
používala oprávnění tohoto adresáře vyšší úrovně (obecně se jedná o výchozí mechanismus).

Jak vidíte, Windows využívá následující schéma oprávnění/práv:

| # | Oprávnění | Práva |
|:-----:|:----------|:---------|
| 1 | Úplná kontrola | Umožňuje: 1, 2, 3, 4, 5, 6, 7 |
| 2 | Změnit | Umožňuje: 2, 3, 4, 5, 6 |
| 3 | Číst a spouštět | Umožňuje: 3, 4 |
| 4 | Zobrazit obsah složky | Umožňuje: 4 (ale nelze spouštět programy) |
| 5 | Číst | Umožňuje: 5 (implikuje: 4) |
| 6 | Zapisovat | Umožňuje: 6 (implikuje: 4) |
| 7 | Speciální oprávnění | Umožňuje: kombinace |

### Vlastnosti oprávnění souborů Windows

Oprávnění souborů Windows lze považovat za oprávnění s **podobnými**
vlastnostmi jako oprávnění souborů (režimů) v UNIXu nebo Linuxu, pouze jsou
reprezentována odlišně. Pokud jste například především uživatelem Unixu/Linuxu,
pravděpodobně jste zvyklí na reprezentaci oprávnění pomocí hodnot 644/666 755/777,
místo jejich popisu výše uvedenými pojmy. Pokud je vám tedy řečeno, abyste použili
hodnotu 644, znamená to:

* Vlastník tohoto souboru jej může číst a zapisovat do něj.
* Skupina vlastníka může soubor číst.
* Všichni ostatní mohou soubor číst.

**Poznámka:** Oprávnění Windows a Unixu (seznamy řízení přístupu) nejsou
zcela ekvivalentní, protože Windows nepoužívá mechanismus *Skupin* stejným
způsobem. Pro účely této diskuse a s ohledem na prostředí webového hostingu je
však lze zjednodušeně považovat za ekvivalentní. V systému Windows se však
***Skupiny*** nepoužívají a ***Všichni*** by měli být odstraněni.
Právě v tomto se Windows a Unix zcela neshodují, lze však *sladit* nebo
*provázat* jejich ekvivalentní významy.

Tento přehled vám ve skutečnosti neposkytne konkrétní příručku k oprávněním
Windows nebo NTFS, ale spíše vysvětlení, jak běžně uváděná číselná oprávnění
ve stylu UNIXu/Linuxu odpovídají oprávněním na počítači se souborovým systémem
NTFS. Soubory umístěné v kořenové složce www nebo public_html, případně v
libovolném adresáři, na který váš web (www.domain.com.au nebo localhost)
odkazuje na pevném disku, by měly být vlastněny vaším uživatelským účtem, ale
pouze pokud tento uživatel není považován za privilegovaného uživatele, jako je
*Administrator* ve Windows nebo *root* v UNIXu/Linuxu. Tyto účty umožňují
příliš rozsáhlý přístup a nikdy by neměly být používány pro každodenní práci.

### Osvědčené postupy

Běžně používané bezpečnostní postupy doporučují, aby všechny **soubory** měly
následující oprávnění.

* **Vlastník:** Čtení a zápis
* **Skupina:** Pouze pro čtení
* **Ostatní:** Pouze pro čtení

Všechny **adresáře/složky** by měly mít následující oprávnění:

* **Vlastník:** Čtení, zápis a spuštění
* **Skupina:** Čtení a spuštění
* **Ostatní:** Čtení a spuštění

Lze namítnout, že se nejedná nutně o *optimální* zabezpečení, je však nutné
najít rovnováhu mezi zabezpečením, funkčností a udržovatelností.
Windows na rozdíl od Unixu nepoužívá samostatný seznam řízení přístupu pro
*spuštění*, ale jednoduše poskytuje kombinaci *Čtení a spuštění*, která
neimplikuje *zápis*. Seznam řízení přístupu *Čtení a spuštění* však implikuje
*Výpis obsahu adresáře*. Pokud tedy máte v adresáři pouze oprávnění *Čtení a
zápis*, ale žádné oprávnění ke *spuštění*, neuvidíte obsah adresáře a můžete
mít také problémy při pokusu spustit soubor prostřednictvím webového prohlížeče.
K jejich úplnému přiřazení nebo porovnání s oprávněními Windows je zapotřebí
určitá znalost oprávnění UNIXu/Linuxu. Následující tabulka by měla pomoci;

| Režim Unixu | ACL Windows | Komentáře |
|:-----:|:----------|:---------|
| 7 | Úpravy | Čtení, zápis a spuštění, měli byste být vlastníkem tohoto souboru |
| 6 | Čtení a zápis |  |
| 5 | Čtení a spuštění | používá se pro většinu aplikací |
| 4 | Pouze pro čtení | zabezpečení prostřednictvím utajení není dobrým postupem |
| 3 | Zápis a spuštění | ve Windows není k dispozici, pokud nejsou použita „Speciální“ oprávnění, která se běžně nepoužívají |
| 2 | Pouze pro zápis | ve Windows není k dispozici, pokud nejsou použita „Speciální“ oprávnění, která se běžně nepoužívají |
| 1 | Pouze spuštění | ve Windows není k dispozici, pokud nejsou použita „Speciální“ oprávnění, která se běžně nepoužívají |

Ve srovnání s režimy Unixu byste při hodnotě 644 tuto hodnotu rozdělili
na tři prvky:

**6**  :  **4**  :  **4**

První číslo představuje oprávnění **vlastníka***, druhé
představuje oprávnění ***skupiny*** a třetí oprávnění ***ostatních***.
Ekvivalent ve Windows by byl:

* **Vlastník** (6) : **Čtení a zápis**
* **Skupina** (4) : **Pouze pro čtení**
* **Ostatní** (4) : **Pouze pro čtení**

Doufejme, že tento příklad poskytuje určitý náhled na to, jak převádět
režimy/oprávnění Unixu na oprávnění/seznamy řízení přístupu Windows. Tento
dokument se nezabývá složitějšími tématy, jako jsou *efektivní*, *zděděná*
nebo *speciální* oprávnění. Navzdory snadnému používání Windows jsou
mechanismy oprávnění a seznamů řízení přístupu společnosti Microsoft ve
skutečnosti poměrně složité a rozsáhlé, tento dokument vám však může poskytnout
rychlou referenci, která pomůže zmírnit některé nejasnosti spojené s převodem
oprávnění mezi Unixem a Windows.

*Přeložil openai.com*