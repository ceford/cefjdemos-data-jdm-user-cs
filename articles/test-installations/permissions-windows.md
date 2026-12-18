<!--
{
    "source": "https://docs.joomla.org/How_do_Windows_file_permissions_work?",
    "title": "Opr\u00e1vn\u011bn\u00ed k soubor\u016fm: Windows",
    "description": " ",
    "author": ""
}
-->

## Úvod

Pro ty z vás, kteří vyvíjejí nebo poskytují své weby Joomla! z prostředí Windows, je někdy obtížné získat relevantní informace týkající se oprávnění. Bohužel je skutečností, že většina webových serverů je provozována v Unixu a že Unix je v tomto prostředí poměrně dobře zdokumentován. Doufejme, že následující informace pomohou objasnit případné nejasnosti a zároveň poskytnou určité vodítko. 

## Přehled webových serverů Windows

Nejprve si proberme rozdíly mezi servery. Obecně se zdá, že většina uživatelů Windows používá buď Apache (Win32), nebo Microsoft IIS. Tyto dva webové servery fungují velmi odlišně a používají mírně odlišné modely poskytování. Apache (Win32) obecně běží na hostitelském počítači jako uživatel, pod kterým byl nainstalován, zatímco IIS se instaluje pod konkrétním uživatelem, ale běží pod nově nainstalovaným uživatelem *IUSR_*. 

## Výchozí oprávnění

Unix ve výchozím nastavení obvykle poskytuje úplný přístup k souborům a adresářům pouze *vlastnícímu* uživateli. Naproti tomu Windows ve výchozím nastavení také přiřadí skupině *Everyone* úplná oprávnění. První věcí, kterou každý dobrý správce Windows udělá, je odebrání oprávnění skupině *Everyone* za účelem zvýšení zabezpečení. Pro testování na místním počítači to pravděpodobně není nutné, ale vysvětluje to, proč v případě, že skupina *Everyone* není odebrána a spustíte nějaký skript pro kontrolu oprávnění nebo kontrolu před instalací Joomla!, budete mít úplná oprávnění *Číst, Zapisovat a Spouštět*. Získáváte oprávnění skupiny *Everyone*. 

## Microsoft Internet Information Server (IIS)

IIS existuje ve dvou hlavních variantách: PWS (Personal WebServer) a IIS (Internet Information Server). V podstatě se jedná o stejnou aplikaci. PWS je pouze osekaná verze IIS určená pro desktopová prostředí, zatímco IIS je určen pro serverová prostředí. PWS vás omezuje na jediný hlavní web, takže instalace aplikací budou obecně umístěny v podadresářích hlavního webu. IIS naproti tomu poskytuje funkce pro provoz virtuálních hostitelů z těchto adresářů a umožňuje provoz více webů.

Vzhledem k různým omezením funkcí PWS neobsahuje *Průvodce oprávněními*, protože se má za to, že není potřebný. Server PWS bude používat pouze jeden uživatel. V IIS bude server používat mnoho uživatelů, proto je nutné různě přiřazovat oprávnění.

Po odebrání účtu *Everyone* zůstává systému Windows IIS účet *IUSR_** s nejvyšší úrovní oprávnění k adresářům webového serveru. Kontrola oprávnění by nyní měla přinést odlišné výsledky. Pouze účet *IUSR_** má úplná oprávnění a ostatní uživatelé by měli získat buď oprávnění *Pouze ke čtení*, nebo žádná oprávnění. Oprávnění jsou určena tím, kterým dalším uživatelům byla ručně přiřazena která oprávnění k adresářům IIS. 

### Přiřazování oprávnění

Přiřazování oprávnění v systému Windows je poměrně jednoduché, ale někdy může být trochu matoucí. Klikněte pravým tlačítkem na příslušnou složku nebo soubor. Výběrem položky *Vlastnosti* nebo *Sdílení a zabezpečení* otevřete podokno správy zabezpečení systému Windows. Výběrem (jedním kliknutím) libovolného uvedeného uživatelského jména se v dolní polovině podokna zobrazí oprávnění, která tento uživatel má. Některá oprávnění mohou být *zašedlá*. Nejsou dostupná buď proto, že aktuální uživatel (pod kterým jste přihlášeni) nemá dostatečně vysoká oprávnění k jejich změně, nebo jsou zděděna z nadřazeného adresáře a byla nastavena tak, aby používala oprávnění tohoto adresáře vyšší úrovně. (Obecně se jedná o výchozí mechanismus.) 

Jak vidíte, Windows používá následující schéma oprávnění/práv: 

| # | Ovládací prvek | Povoluje č.     |
| :---:        |:----   | :--- |
| 1.|  Úplné řízení | Povoluje: 1, 2, 3, 4, 5, 6, 7 |
| 2.| Úpravy | Povoluje: 2, 3, 4, 5, 6 |- |
| 3.| Čtení a spuštění | Povoluje: 3, 4  |- | 
| 4.| Výpis obsahu složky | Povoluje: 4 (ale nelze spouštět programy)  |- |
| 5.| Čtení | Povoluje: 5 (implikuje: 4) |- |
| 6.| Zápis | Povoluje: 6 (implikuje: 4) |- |
| 7.| Zvláštní oprávnění | Povoluje: kombinace |

### Vlastnosti oprávnění k souborům ve Windows

Oprávnění k souborům ve Windows lze chápat jako oprávnění k souborům (režimy) v UNIXu nebo Linuxu s podobnými vlastnostmi. Pouze jsou reprezentována odlišně. Pokud jste například především uživatel Unixu/Linuxu, pravděpodobně jste zvyklí na reprezentaci oprávnění pomocí hodnot 644/666 755/777 namísto jejich popisu výše uvedenými termíny. Když tedy použijete hodnotu 644, znamená to:

- Vlastník tohoto souboru jej může číst a zapisovat do něj.
- Skupina vlastníka může soubor číst.
- Všichni ostatní mohou soubor číst.

**Poznámka:** Oprávnění Windows a Unixu (seznamy řízení přístupu) nejsou zcela ekvivalentní; Windows nepoužívá mechanismus *Skupiny* stejným způsobem. Pro účely této diskuse a s ohledem na prostředí webhostingu je lze považovat za ekvivalentní. Ano, ve Windows se však *Skupiny* nepoužívají a *Všichni* by měli být odebráni. Právě zde se Windows a Unix zcela neshodují, ale lze *sladit* nebo *korelovať* ekvivalentní významy.

Tento přehled vám ve skutečnosti neposkytne průvodce oprávněními specifickými pro Windows nebo NTFS, ale spíše porozumění tomu, jak běžně uváděná číselná oprávnění ve stylu UNIXu/Linuxu odpovídají počítači se souborovým systémem NTFS. Soubory umístěné v kořenové složce `www` nebo `public_html` či v libovolném adresáři, na který na vašem pevném disku ukazuje váš web (`www.domain.com` nebo `localhost`), by měly být vlastněny vaším uživatelským účtem, ale pouze pokud tento uživatel není považován za privilegovaného uživatele, jako je například *Administrator* ve Windows nebo *root* v UNIXu/Linuxu. Tyto účty umožňují příliš rozsáhlý přístup a nikdy by neměly být používány pro každodenní práci.

### Osvědčené postupy

Běžně používané bezpečnostní postupy doporučují, aby všechny **soubory** měly následující oprávnění.

- **Vlastník** Čtení a zápis
- **Skupina** Pouze čtení
- **Ostatní** Pouze čtení

Všechny **adresáře/složky** by měly mít následující oprávnění.

- **Vlastník** Čtení, zápis a spuštění
- **Skupina** Čtení a spuštění
- **Ostatní** Čtení a spuštění

Lze namítnout, že to nemusí být nutně *optimální* zabezpečení, ale je třeba najít rovnováhu mezi bezpečností, funkčností a udržovatelností.

Windows na rozdíl od Unixu neudržuje samostatný seznam řízení přístupu pro *Spuštění*, ale jednoduše poskytuje kombinované oprávnění *Čtení a spuštění*, které neimplikuje *Zápis*. Seznam řízení přístupu *Čtení a spuštění* však zahrnuje také možnost *Výpis obsahu adresáře*. Pokud tedy máte k adresáři pouze oprávnění *Čtení a zápis*, ale nemáte oprávnění *Spuštění*, nebudete moci zobrazit obsah adresáře a můžete mít také problémy při pokusu spustit soubor prostřednictvím webového prohlížeče. K úplnému převedení a korelaci oprávnění UNIXu/Linuxu s oprávněními Windows je zapotřebí určité porozumění oprávněním UNIXu/Linuxu. Následující tabulka by vám měla pomoci:

| Režim Unixu | ACL Windows | Komentáře|
|:-----------:| :----   | :--- |
| 7 | Změna| Čtení, zápis a spuštění; měli byste být vlastníkem tohoto souboru |
| 6 | Čtení a zápis | |
| 5 | Čtení a spuštění| používá se pro většinu aplikací |
| 4 | Pouze čtení | zabezpečení prostřednictvím utajení není dobrým postupem |
| 3 | Zápis a spuštění | ve Windows není k dispozici, pokud nejsou použita *Speciální* oprávnění; běžně se nepoužívá |
| 2 | Pouze zápis | ve Windows není k dispozici, pokud nejsou použita *Speciální* oprávnění; běžně se nepoužívá |
| 1 | Pouze spuštění | (ve Windows není k dispozici, pokud nejsou použita *Speciální* oprávnění; běžně se nepoužívá) |

Ve srovnání s režimy Unixu, když vidíte něco jako 644, rozdělte to na tři prvky:

První číslo představuje oprávnění vlastníka, druhé představuje oprávnění skupiny a třetí oprávnění ostatních. Ekvivalent ve Windows by byl:

- **Vlastník** (6) Čtení a zápis
- **Skupina** (4) Pouze čtení
- **Ostatní** (4) Pouze čtení

Doufejme, že tento příklad poskytne určitý vhled do toho, jak korelovat režimy/oprávnění Unixu s oprávněními/seznamy řízení přístupu Windows. Tento dokument nezahrnuje složitější témata, jako jsou *Efektivní*, *Zděděná* nebo *Speciální* oprávnění. Navzdory snadnému používání Windows jsou mechanismy oprávnění a seznamů řízení přístupu společnosti Microsoft ve skutečnosti poměrně složité a rozsáhlé, ale tento text vám může poskytnout rychlou referenci, která pomůže zmírnit některé nejasnosti spojené s převodem oprávnění mezi Unixem a Windows.

*Přeložil openai.com*

