<!--
{
    "source": "https://docs.joomla.org/Installing_an_extension",
    "title": "Instalace roz\u0161\u00ed\u0159en\u00ed",
    "description": " ",
    "author": ""
}
-->

## Dokumentace k rozšíření

Před zahájením je vždy vhodné přečíst si dokumentaci související
s rozšířením. Většina rozšíření má domovské stránky a fóra a je
dobré se na ně nejprve podívat. Pokud je součástí rozšíření soubor README,
měli byste si ho přečíst. Mohou v něm být uvedeny zvláštní pokyny k instalaci
nebo konfiguraci.

## Instalace rozšíření v systému

Formulář Systém / Instalace / Rozšíření je poměrně dobře popsán na obrazovce
nápovědy. Méně zřejmé je, že každá z metod instalace je zásuvný modul. V prvních
vydáních Joomla 4 byl zásuvný modul Instalace z webu na prvním místě seznamu
a je možné, že tomu tak stále je ve verzích, které byly aktualizovány. Mít
tuto metodu na prvním místě je nepohodlné, pokud obvykle používáte jednu
z ostatních metod, protože načtení dat ze stránek katalogu rozšíření Joomla
trvá několik sekund.

Změna pořadí:

- Přejděte na **Domovská nástěnka / Zásuvné moduly**
- Z rozbalovacího filtru **Vybrat typ** vyberte **installer**.
- Vyberte ikonu **Pořadí řazení**, aby se zobrazily úchyty pro řazení
  (svislá elipsa).
- Přetáhněte položku **Installer - Install from Web** na konec
  seznamu.
- Vraťte se do části **Systém / Instalace / Rozšíření**, abyste zobrazili výsledek.

Nyní jste připraveni použít jednu ze standardních metod instalace.

### Nahrát soubor balíčku

U většiny rozšíření a pro většinu uživatelů bude postup následující:

- Stáhněte rozšíření do svého počítače jako balíček zip.
- V administraci svého webu Joomla vyberte
  **Systém → Instalace → Rozšíření**.
- Na kartě **Nahrát soubor balíčku** vyberte tlačítko *Vyhledat soubor*
  a vyberte balíček rozšíření ve svém místním počítači nebo soubor přetáhněte
  ze správce souborů.
- Proces nahrávání a instalace se spustí automaticky.
- Některá rozšíření mohou poskytovat další pokyny k instalaci.
- Upozorňujeme, že moduly a zásuvné moduly je obvykle nutné povolit, než začnou fungovat.

### Instalace ze složky

Některá rozšíření mohou být pro použití metody Nahrát soubor balíčku příliš velká,
obvykle kvůli limitu *Maximální velikost nahrávaného souboru* nastavenému
poskytovatelem hostingu. V takovém případě můžete použít metodu Instalace ze složky.

- Vytvořte dočasný adresář na místním pevném disku a rozbalte
  archivní soubor rozšíření do tohoto dočasného adresáře.
- Pomocí FTP nahrajte obsah tohoto adresáře (včetně souborů a podadresářů)
  do adresáře /tmp kořenového adresáře Joomla na serveru tak,
  abyste měli cestu jako /tmp/acmeextension.
- Do pole Instalační adresář zadejte adresář na serveru, kam jste nahráli soubory
  a podadresáře balíčku, například
  /home/username/public_html/tmp/acmeextension.
- Vyberte tlačítko **Zkontrolovat a nainstalovat** a Joomla! nainstaluje obsah
  zadaného adresáře.

### Instalace z URL

Místo stažení souboru zip do místního počítače můžete jednoduše použít
URL pro stažení. Joomla soubor zip načte přímo a ušetří kroky stahování
a nahrávání z předchozích metod.

### Instalace z webu

Tato možnost umožňuje nainstalovat rozšíření přímo z katalogu rozšíření Joomla!
Počáteční seznam je seřazen podle počtu recenzí, ale můžete vybrat kategorii
a rychle tak najít seznam rozšíření, která mohou vyhovovat vašim potřebám.

## Instalace rozšíření pomocí funkce Objevit

Jak je popsáno na obrazovce nápovědy, funkce Objevit umožňuje instalovat
rozšíření, která jsou pro některé systémy příliš velká, zejména
v prostředích levného sdíleného hostingu. Méně zřejmé může být,
že na své hostingové službě budete muset vytvořit složky na různých místech,
obvykle:

- Nahrajte soubory webu do siteroot/components/com_mybigcomponent
- Nahrajte soubory administrace do
  siteroot/administrator/components/com_mybigcomponent
- Nahrajte média (css a javascript) do siteroot/media/com_mybigcomponent
- Nahrajte jazykové soubory webu do siteroot/language/en-GB, pokud nejsou
  ve složce s jazykem ve složce webu komponenty.
- Nahrajte jazykové soubory administrace do
  siteroot/administrator/language/en-GB, pokud nejsou ve složce
  s jazykem ve složce administrace komponenty.

Po dokončení by funkce Objevit měla komponentu najít a umožnit její instalaci
a komponenta by skutečně mohla fungovat.

## Jazyky instalace systému

Výchozím jazykem je angličtina GB. Nelze ji odebrat ani nainstalovat.
Možná to není zřejmé, ale každá stránka nejprve načte odpovídající řetězce
en-GB, aby se zajistilo, že se klíče jazyků používané programátory nezobrazí
ve výstupu stránky. Pokud uživatel vybral jiný jazyk než angličtinu, načte se
jazyk uživatele a přepíše anglické řetězce. Pokud jazyk nebyl přeložen úplně,
výsledkem bude směs jazyka uživatele a anglických řetězců. Může to vypadat
zvláštně, ale je to lepší než směs jazyka uživatele a klíčů používaných programátory.

Ze seznamu dostupných jazyků vyberte ten, který potřebujete nainstalovat.
Některé jsou označeny zeleným tlačítkem, které znamená, že jsou aktuální
s používanou verzí Joomly. Jiné jsou označeny žlutým tlačítkem, které znamená,
že nejsou zcela aktuální. Přesto je klidně nainstalujte. Na některých místech,
kde by měl být váš vybraný jazyk, můžete vidět anglická slova. Nemělo by jich
však být mnoho.

*Přeložil openai.com*