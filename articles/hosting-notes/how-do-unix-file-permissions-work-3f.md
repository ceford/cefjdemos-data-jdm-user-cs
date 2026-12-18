<!--
{
    "source": "https://docs.joomla.org/How_do_UNIX_file_permissions_work%3F",
    "title": "Opr\u00e1vn\u011bn\u00ed soubor\u016f UNIX",
    "description": " ",
    "author": ""
}
-->

Oprávnění souborů v Unixu/Linuxu mohou být matoucí. Základní oprávnění UNIXu
se dělí do tří kategorií;

    Oprávnění vlastníka : Řídí váš vlastní přístup k souborům.
    Oprávnění skupiny : Řídí přístup vás a kohokoli ve vaší skupině.
    Oprávnění ostatních : Řídí přístup všech ostatních.

V Unixu můžete při konfiguraci oprávnění definovat různá oprávnění pro každou
z těchto tří kategorií uživatelů. V prostředí webového serveru se oprávnění
používají k řízení toho, kteří vlastníci webů mohou přistupovat ke kterým
adresářům a souborům.

## Jak vypadají oprávnění Unixu?

Při zobrazení souborů prostřednictvím příkazového řádku pomocí unixového příkazu `ls -l`
uvidíte řádky podobné následujícímu, jeden pro každý soubor a adresář:
```
drwxr-xr-x@  7 username  usergroup    224 13 Feb 10:48 includes
-rw-r--r--@  1 username  usergroup   1060 13 Apr 21:00 index.php
```

Vysvětlení:
* První znak na řádku je d pro adresář nebo - pro soubor, případně ...
* Dalších 9 znaků tvoří 3 skupiny po 3 znacích označujících čtení (r), zápis (w) a
spouštění (x), nebo symbol mínus (-) znamenající žádný přístup, a to pro vlastníka, skupinu
a ostatní.
* Symbol @ je jedním z několika možných rozšířených atributů,
* Číslo před uživatelským jménem je hloubka adresáře.
* Dvě jména jsou uživatelské jméno vlastníka a uživatelská skupina,
* Následující celé číslo je velikost souboru v bajtech.
* U novějších položek následuje datum s časem, u starších položek rok.
* Nakonec je uveden název souboru nebo adresáře.

V nástroji FTP může být pořadí jiné a může zde být více nebo méně
informací.

### Vlastník (uživatel) souvisí s uživatelským jménem

Vlastníkem (uživatelem) jste obvykle vy, tato oprávnění se budou uplatňovat na
název vašeho hostingového účtu.

### Skupina souvisí s uživatelskou skupinou

Oprávnění skupiny se budou uplatňovat na ostatní osoby, které jsou ve
stejné skupině jako vy; v hostingovém prostředí se jen velmi zřídka
vyskytují další osoby ve stejné skupině jako vy. To chrání vaše soubory a
adresáře před zpřístupněním komukoli jinému, kdo může mít také
hostingový účet na stejném serveru jako vy.

### Ostatní se týká všech ostatních

Oprávnění pro ostatní budou uplatněna na kohokoli dalšího na
serveru, kdo nejste vy a zároveň není ve vaší skupině. V prostředí
webového serveru, kde za běžných okolností nikdo další není ve vaší
skupině, se tedy jedná o všechny ostatní, kdo přistupují k serveru,
kromě vás. Každá ze tří sad oprávnění je definována následujícím
způsobem;

    r = Oprávnění ke čtení
    w = Oprávnění k zápisu
    x = Oprávnění ke spuštění

    Vlastník Skupina Ostatní
    r w x r w x r w x

Jak již mnozí z vás vědí, oprávnění se obvykle vyjadřují číselnou
hodnotou, například 755 nebo 644. Jak to tedy souvisí s tím, o čem jsme
hovořili výše? Každému znaku oprávnění je přiřazena číselná hodnota,
která se přiřazuje v každé sadě tří oprávnění, takže potřebujeme použít
pouze tři hodnoty a znovu je použít pro každou sadu.

    Vlastník Skupina Ostatní
    r w x r w x r w x
    4 2 1 4 2 1 4 2 1

Nyní, když máme hodnotu reprezentující každé oprávnění, můžeme je
vyjádřit číselně. Hodnoty se jednoduše sečtou v příslušných sadách po
třech, čímž získáme tři čísla, která nám řeknou, jaká oprávnění jsou
nastavena. Pokud nám někdo řekne, že soubor má oprávnění 777, znamená
to, že platí následující.

    Vlastník Skupina Ostatní
    r w x r w x r w x
    4 2 1 4 2 1 4 2 1

Tedy...

      4+2+1 4+2+1 4+2+1
    =   7     7     7

Vlastník souboru by měl plná oprávnění ke čtení, zápisu a spuštění,
stejně jako skupina, a také všichni ostatní by mohli soubor číst,
zapisovat do něj a spouštět jej. Standardní výchozí oprávnění, která
server běžně přiřazuje souborům a adresářům, jsou;

    Soubory = 644
    Adresáře = 755

Tato oprávnění by u souborů znamenala;

    644 = rw- r-- r--
    Vlastník má oprávnění ke čtení a zápisu
    Skupina má pouze oprávnění ke čtení
    Ostatní mají pouze oprávnění ke čtení

a u adresářů;

    755 = rwx r-x r-x
    Vlastník má oprávnění ke čtení, zápisu a spuštění
    Skupina má pouze oprávnění ke čtení a spuštění
    Ostatní mají pouze oprávnění ke čtení a spuštění

Nyní se situace může trochu zkomplikovat, když začneme hovořit o
sdílených webových serverech. Software webového serveru bude spuštěn
pod vlastním uživatelským jménem a názvem skupiny. Většina serverů je
nakonfigurována tak, aby používala jako uživatelské jméno a název
skupiny buď „apache“ a „apache“, nebo „nobody“ a „nobody“. Zde je
problém. Váš webový server běží pod vlastním uživatelem a tento uživatel
nejste vy ani není ve vaší skupině, takže se na něj první dvě sady
oprávnění nevztahují. Platí pro něj pouze oprávnění pro všechny ostatní.
Pokud tedy nastavíte oprávnění podobná hodnotě 640 pro soubory na svém
webu, webový server nebude moci soubory vašeho webu spouštět.

    640 = rw- r-- ---
    Vlastník má oprávnění ke čtení a zápisu
    Skupina má pouze oprávnění ke čtení
    Ostatní nemají žádná oprávnění

Webovému serveru nejsou přiřazena vůbec žádná oprávnění a nemůže soubor
spouštět, zapisovat do něj, a co je důležitější, dokonce ani číst, aby
jeho obsah doručil do prohlížeče návštěvníka webu. Pokud by adresáři
byla přiřazena oprávnění 750, mělo by to stejný účinek, protože webový
server nemá oprávnění ani ke čtení souborů v adresáři, i kdyby soubory
uvnitř tohoto adresáře měly vhodná oprávnění.

    750 = rw- r-x ---
    Vlastník má oprávnění ke čtení a zápisu
    Skupina má oprávnění ke čtení a spuštění
    Ostatní nemají žádná oprávnění

Adresáře mají ještě jednu zvláštnost. Pokud není v sadě oprávnění pro
ostatní nastaveno oprávnění ke spuštění, nebude program moci přistupovat
k souborům uvnitř adresáře, i když jsou nastavena oprávnění ke čtení a
zápisu, pokud program neběží pod daným uživatelem nebo skupinou.
Nastavení oprávnění ke spuštění umožňuje programu „spouštět“ příkazy
v adresáři, takže pokud není nastaveno, program (v našem případě
webový server) nemůže spustit příkaz „číst“, a proto nemůže doručit váš
soubor do webového prohlížeče uživatele.

## Jak to souvisí s Joomlou?

Dobrá otázka. Především by to bylo důležité během procesu webové
instalace. Pokud si vzpomenete, když jste spouštěli webovou instalaci
Joomly!, hledali jsme konkrétní adresáře, které měly být označeny jako
zapisovatelné. Nacházíme poměrně velké množství příspěvků, které buď
uvádějí, že během instalace nastaly problémy s oprávněními, nebo se ptají,
jaká oprávnění se doporučují. Někteří dokonce považují zprávu požadující
oprávnění „Writable“ za příliš vágní.

Bohužel, protože webová instalace neví, jak je váš server
nakonfigurován, nemůže být konkrétnější. Jakmile však porozumíte
nastavení oprávnění a budete něco vědět o prostředích webových serverů,
zjistíte, že pojem *zapisovatelný* je ve skutečnosti velmi konkrétní a
zcela dostačujícím popisem toho, co Joomla! potřebuje. Když se vrátíme
k výše uvedeným informacím, možná si vzpomenete, že oprávnění k
*zápisu* lze nastavit na třech místech:

    Zápis pro vlastníka
    Zápis pro skupinu
    Zápis pro ostatní

Nezapomeňme také, že webový server obvykle neběží pod vaším uživatelským
účtem ani ve stejné skupině. Když spouštíte webovou instalaci z
prohlížeče, k souborům se pokouší přistupovat webový server, takže se na
něj vztahují oprávnění pro „ostatní“. Pokud oprávnění pro „ostatní“
webovému serveru neumožňují číst, zapisovat nebo spouštět příkazy v
adresářích Joomly!, zobrazí se zpráva, že adresáře nejsou
*zapisovatelné*.

V takovém případě budete muset u adresářů uvedených ve webové instalaci
nastavit oprávnění pro ostatní na hodnotu „7“. Celková oprávnění tedy
mohou vypadat například jako 757, v nejhorším případě možná budete muset
nastavit 777. Tato velmi otevřená oprávnění lze po dokončení instalace
změnit zpět na 755, čímž pomůžete zabezpečit své adresáře a soubory.

    757 = rwx r-x rwx
    Vlastník má oprávnění ke čtení, zápisu a spuštění
    Skupina má oprávnění ke čtení a spuštění
    Ostatní mají oprávnění ke čtení, zápisu a spuštění

Aby to bylo ještě matoucí, mnoho poskytovatelů hostingu používá software
nazývaný phpsuExec nebo suExec. Tyto nástroje mění způsob běhu webového
serveru: webový server obvykle neběží pod vaším uživatelským jménem, ale
v tomto případě ano. Použití oprávnění pro *ostatní* proto nemusí být
nutné. Nyní možná stačí nastavit adresáře jako *zapisovatelné* pro vaše
vlastní uživatelské jméno a název skupiny, což umožňuje nastavit oprávnění
adresářů na 755 nebo 775 namísto 757 či 777.

    755 = rwx r-x r-x
    Vlastník má oprávnění ke čtení, zápisu a spuštění
    Skupina má oprávnění ke čtení a spuštění
    Ostatní mají oprávnění ke čtení a spuštění

    775 = rwx rwx r-x
    Vlastník má oprávnění ke čtení, zápisu a spuštění
    Skupina má oprávnění ke čtení, zápisu a spuštění
    Ostatní mají oprávnění ke čtení a spuštění

Webový server bude stále potřebovat oprávnění ke spuštění nastavené pro
uživatelské jméno a oprávnění ke čtení a spuštění nastavené pro název
skupiny, aby mohl spouštět příkaz ke čtení souborů uvnitř adresáře. I
tato oprávnění lze po dokončení webové instalace opět snížit na 755.
Tím jsou pokryty základy týkající se adresářů. Co soubory? Zde je vše
o něco jednodušší. Většině souborů, které Joomla! používá, budou zcela
vyhovovat výchozí oprávnění 644.

    644 = rw- r-- r--
    Vlastník má oprávnění ke čtení a zápisu
    Skupina má oprávnění ke čtení
    Ostatní mají oprávnění ke čtení

To platí, pokud nepotřebujete zapisovat do souborů z webového serveru.
Pokud tuto potřebu máte, platí pro soubory stejná pravidla jako pro
adresáře. Jeden soubor, který možná budete chtít nastavit jako
„zapisovatelný“ pro webový server, je soubor configuration.php. Jde o
konfigurační soubor Joomly! Pokud plánujete měnit konfiguraci
prostřednictvím rozhraní pro správu webu, bude tento soubor muset být
pro webový server zapisovatelný.

Pokud váš server potřeboval během instalace nastavit oprávnění adresářů
na „zapisovatelná pro ostatní“, bude tento soubor pravděpodobně také
potřebovat oprávnění 757 nebo 777. Ponechat tento soubor s oprávněními
757 nebo 777 je však nebezpečné, protože tím všem umožníte přístup k
„zápisu“. Mnoho zneužití webových stránek této skutečnosti využívá,
takže obecně se nedoporučuje ponechávat tento soubor s těmito
oprávněními.

Pokud je na vašem webovém serveru nainstalován některý z nástrojů SU a
pro instalaci jste potřebovali nastavit u adresářů pouze 755, pak
pravděpodobně budete muset u tohoto souboru nastavit pouze 755 nebo 775,
aby bylo možné jej upravovat prostřednictvím rozhraní pro správu. Tato
oprávnění jsou obecně považována za bezpečnější než 757 nebo 777.

Závěrem: jaká oprávnění by měla být nastavena pro instalaci Joomly?
Jak vidíte, záleží na konkrétní situaci!

Vím, že to není tak užitečné, jak byste si přáli, a rozhodně nejde o
jednoznačnou odpověď. Obecně však po instalaci můžete všechna
nezabezpečená nastavení s hodnotou „7“ změnit zpět na něco bezpečnějšího.
Například:

    Soubory = 644
    Adresáře = 755

Tato oprávnění by pro soubory znamenala:

    644 = rw- r-- r--
    Vlastník má oprávnění ke čtení a zápisu
    Skupina má pouze oprávnění ke čtení
    Ostatní mají pouze oprávnění ke čtení

a pro adresáře:

    755 = rwx r-x r-x
    Vlastník má oprávnění ke čtení, zápisu a spuštění
    Skupina má pouze oprávnění ke čtení a spuštění
    Ostatní mají pouze oprávnění ke čtení a spuštění

Pokud máte přístup k shellu přes SSH, můžete z příkazového řádku spustit
následující příkazy a resetovat všechny soubory a adresáře na výchozí
oprávnění serveru 755 a 644. Přejděte do kořenového adresáře („ / “)
vaší instalace Joomla! a poté spusťte:

    find . -type f -exec chmod 644 {} \;
    find . -type d -exec chmod 755 {} \;

Pokud máte přístup pouze přes FTP, může jít o časově velmi náročnou práci,
pokud jste však během instalace, která byla požadována, nezměnili více
adresářů, mělo by stačit resetovat přibližně 10 adresářů
a soubor *configuration.php*.

Mějte na paměti, že k instalaci rozšíření nebo šablon po samotné instalaci
Joomla! může být nutné znovu zvýšit výchozí oprávnění u příslušných adresářů
pouze po dobu instalace; po nainstalování doplňku je můžete opět snížit.

Pokud se rozhodnete používat *ukládání do mezipaměti*, bude muset být adresář
mezipaměti *zapisovatelný* uživatelem webového serveru, aby do něj mohl
zapisovat své dočasné soubory.

## Rekurzivní oprava oprávnění

V okně terminálu spusťte z kořenového adresáře webu Joomla! následující
příkazy a nastavte oprávnění souborů a složek na výchozí hodnoty Joomla!.

find . -type f -exec chmod 644 {} \;
find . -type d -exec chmod 755 {} \;

Poznámka: Příkaz find předpokládá, že má začít v aktuálním adresáři.
Pro jistotu přejděte do adresáře public_html a jako první argument zadejte cestu.
Některé shelly, například bash v systému Apple OS X, vyžadují, aby byla
v příkazu find zadána cesta.

Po změně oprávnění otestujte všechna rozšíření třetích stran.

*Přeložil openai.com*