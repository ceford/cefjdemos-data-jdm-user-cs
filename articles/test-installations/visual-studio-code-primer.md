<!--
{
    "source": "https://docs.joomla.org/Visual_Studio_Code_Primer",
    "title": "\u00davod do Visual Studio Code",
    "description": " ",
    "author": ""
}
-->

## VS Code – oblíbené bezplatné IDE

Z Wikipedie:

> Visual Studio Code, běžně označovaný také jako VS Code, je
> editor zdrojového kódu vytvořený společností Microsoft pro Windows,
> Linux a macOS. Mezi jeho funkce patří podpora ladění, zvýrazňování
> syntaxe, inteligentní doplňování kódu, fragmenty kódu, refaktorování
> kódu a integrovaný Git. Uživatelé mohou měnit motiv, klávesové zkratky
> a předvolby a instalovat rozšíření, která přidávají další funkce.

## Instalace

Výchozí stránka webu VS Code
obsahuje rozevírací seznam pro každou podporovanou platformu. Je
pravděpodobné, že vaše platforma bude předem vybrána. Stačí tedy
stáhnout a nainstalovat a můžete začít.

### Začínáme

Stránka VS Code *Začínáme* obsahuje několik položek *Začít*, seznam
položek *Nedávné* a krátký seznam *Průvodců*. Pokud s VS Code začínáte
úplně od začátku, doporučujeme si je projít. Zaberou jen několik minut.

Dokumentace VS Code je dostupná v nabídce *Nápověda / Dokumentace*.
[Úvodní videa](https://code.visualstudio.com/docs/getstarted/introvideos) 
určitě stojí za zhlédnutí. Každé trvá 2 až 6 minut a poskytuje vynikající 
úvod do funkcí VS Code. 

Oficiální dokumentace je tím správným místem, pokud chcete vyhledat 
konkrétní informace.

### Rozšíření VS Code

VS Code lze používat pro jakýkoli typ textu včetně široké škály
programovacích jazyků. S JavaScriptem funguje bez přidávání
rozšíření. Jiné jazyky jsou rozpoznávány podle kontextu, takže pokud
začnete vytvářet a ukládat kód v PHP, pravděpodobně budete vyzváni k
instalaci balíčku PHP Support.

Kliknutím na ikonu *Rozšíření* na levém *panelu aktivit* zobrazíte, co
máte nainstalováno a co je doporučeno. Budete potřebovat rozšíření PHP
Debug!

### Rozvržení obrazovky VS Code

Některé pojmy používané v následujících pokynech:

- **Panel aktivit** úzký panel na levé straně obrazovky. Výběrem libovolné
  ikony otevřete nebo zavřete primární postranní panel.
- **Primární postranní panel** po otevření zobrazuje podrobnosti vybrané
  aktivity.
- **Stavový řádek** v dolní části obrazovky. Zobrazuje, co se právě děje.
- **Panel** oblast pod textovými editory určená k zobrazení dalších
  informací.

Výběrem ikony rozvržení vpravo nahoře otevřete nebo zavřete kteroukoli z
těchto položek.

## Programování rozšíření pro Joomla

Při vytváření rozšíření je vaším cílem vytvořit soubor zip, který můžete
nainstalovat do fungujícího webu Joomla. Potřebujete tedy složku, která
bude obsahovat váš kód. Ta by měla být ve vašem osobním prostoru pro
soubory na notebooku nebo stolním počítači používaném pro lokální vývoj.
Neměla by být ve stromu vašeho webu. Mohli byste například použít
*~/jextensions* pro podsložky různých rozšíření. Já používám *~/git*,
protože je krátké a snadno se píše, i když to může být matoucí, protože
každá podsložka používá samostatný repozitář git.

### Ukázkový kód

Pokud byste chtěli ukázkový kód, na kterém můžete pracovat, je na
GitHubu dostupné rozšíření s názvem *mod_debugme*. Jak název napovídá,
jedná se o modul s několika chybami. Kromě kódu modulu obsahuje také
soubor *build.xml*, který ilustruje jeden ze způsobů automatizace
sestavení pro testování a vytvoření souboru zip.

Modul je navržen tak, aby zobrazoval několik následujících událostí
(ve výchozím nastavení 3) – narozenin – ze seznamu uloženého v databázové
tabulce. Dalo by se představit, že se používá v kanceláři nebo na
rodinném webu s očekáváním dortu.

Nejlepší může být začít používáním příkazů git z příkazového řádku.
Nejprve vytvořte složku pro svůj kód a potom naklonujte vzdálený
repozitář:
```sh
    mkdir ~/git
    cd ~/git
    git clone https://github.com/ceford/j4xdemos-mod-debugme
```

Odpověď by měla trvat jen několik sekund:
```sh
    Cloning into 'j4xdemos-mod-debugme'...
    remote: Enumerating objects: 23, done.
    remote: Counting objects: 100% (23/23), done.
    remote: Compressing objects: 100% (16/16), done.
    remote: Total 23 (delta 3), reused 23 (delta 3), pack-reused 0
    Unpacking objects: 100% (23/23), done.
```

Chvíli si prohlédněte obsah složky:
```sh
    cd j4xdemos-mod-debugme
    ls -al
    total 16
    drwxr-xr-x   6 ceford  staff   192  2 Sep 17:48 .
    drwxr-xr-x   3 ceford  staff    96  2 Sep 17:48 ..
    drwxr-xr-x  12 ceford  staff   384  2 Sep 17:48 .git
    -rw-r--r--   1 ceford  staff  1402  2 Sep 17:48 README.md
    -rw-r--r--   1 ceford  staff   927  2 Sep 17:48 build.xml
    drwxr-xr-x   8 ceford  staff   256  2 Sep 17:48 mod_debugme
```

Složka *.git* obsahuje informace o repozitáři. Soubor *README.md* je
dokument ve formátu markdown, který popisuje tento repozitář. Soubor
*build.xml* se používá k sestavení rozšíření pomocí externího nástroje
Phing – popsaného později. Složka *mod_debugme* obsahuje kód
rozšíření.

### Instalace do Joomly

Komprimujte složku rozšíření a vytvořte instalovatelný soubor zip:
```sh
    zip -r mod_debugme.zip mod_debugme
```

Nyní můžete soubor zip nainstalovat do webu Joomla, který používáte k
testování. Po instalaci musíte vytvořit modul webu a přiřadit jej k
pozici modulu. Protože se jedná o nefunkční modul, můžete jej při práci
přiřadit k pozici na *Všech stránkách*; nebo jej můžete přiřadit k
pozici na jediné stránce; případně jej můžete umístit do článku, který
má vlastní položku nabídky.

Po instalaci soubor zip smažte.

### Zapnutí režimu ladění

V Globální konfiguraci Joomly nastavte *Debug System* na *Yes* a *Error
Reporting* na *Maximum*.

Když otevřete stránku obsahující chybný modul, zobrazí se trasování zásobníku,
které vám řekne, kde byla vyvolána chyba.

![trasování zásobníku ve VS Code](../../../en/images/test-installations/visual-studio-code-primer/01-vscode-primer-stack-trace.png)

Někdy se chyba v kódu nachází na prvním řádku trasování zásobníku.
V opačném případě, pokud je chyba vyvolána v kódu knihovny, například
předáním neplatných dat databázové funkci, může se chyba v kódu nacházet
níže v seznamu volání funkcí.

## Otevření složky rozšíření ve VS Code

Ve VS Code použijte položku nabídky File / Open Folder a vyhledejte a otevřete
složku obsahující místní kopii kódu rozšíření *mod_debugme*.
Měli byste vidět něco podobného jako následující:

![zobrazení složky ve VS Code](../../../en/images/test-installations/visual-studio-code-primer/02-vscode-primer-screen.png)

Problém možná dokážete diagnostikovat už pouhým přečtením kódu. V
případě chyby *Class "DebugHelper" not found* uvidíte, že několik řádků
předtím byl zakomentován příkaz *use*.
Zapomenout vložit příkaz *use* je během počátečního vývoje běžná chyba!

Opravte tento problém a poté modul znovu zkomprimujte a nainstalujte. Tento
krok začne být poněkud zdlouhavý, pokud máte problémů více. Právě zde se
hodí nástroje pro sestavení.

## Phing

Phing je nástroj příkazového řádku dostupný pro všechny platformy, který
slouží k sestavování softwarových balíčků pomocí instrukcí uložených v souboru
XML, ve výchozím nastavení pojmenovaném build.xml. Při práci s kódem
rozšíření jej lze použít ke dvěma účelům:

- zkopírovat změněné soubory ze zdrojové složky rozšíření na správná
  místa ve složce vašeho webu.
- vygenerovat nový soubor zip pro nové instalace.

Stáhněte a nainstalujte Phing. K dispozici jsou i jiné nástroje pro sestavení!
Phing můžete nainstalovat do vlastní složky bin nebo do systémové složky
bin. Musíte si poznamenat cestu ke kódu Phingu. V tomto příkladu je to
*~/bin/phing-latest.phar*. Po přechodu do složky obsahující kód rozšíření
jej můžete vyzkoušet z příkazového řádku:
```sh
    cd ~/git/j4xdemos-mod-debugme
    php ~/bin/phing-latest.phar
```

Odpověď:
```sh
    Buildfile: /Users/ceford/git/j4xdemos-mod-debugme/build.xml

    mod_debugme > main:
          ... Any copied files will be mentioned here
          [zip] Building zip: /Users/ceford/zips/mod_debugme.zip

    BUILD FINISHED

    Total time: 0.0863 seconds
```

## Úlohy VS Code

Chcete-li spouštět Phing z VS Code, musíte vytvořit soubor *tasks.json*
ve složce *.vscode* v kořenové složce *j4xdemos-mod-debugme*. Pokud
složka *.vscode* neexistuje, nejprve ji vytvořte. Poté vytvořte soubor
*tasks.json* a zadejte do něj následující kód:
```json
    {
        // See https://go.microsoft.com/fwlink/?LinkId=733558
        // for the documentation about the tasks.json format
        "version": "2.0.0",
        "tasks": [
          {
            "label": "Build mod_debugme",
            "type": "shell",
            "command": "php ~/bin/phing-latest.phar",
            "windows": {
              "command": "php ~/bin/phing-latest.phar"
            },
            "group": "build",
            "presentation": {
              "reveal": "always",
              "panel": "shared"
            }
          }
        ]
    }
```

Uživatelé Windows musí opravit příkaz specifický pro Windows. Nyní můžete
rozšíření sestavit pomocí nabídky *Terminal / Run Build Task*. Výsledek
příkazu by se měl zobrazit v panelu Terminál pod oblastí pro úpravy.
```sh
      *  Executing task: php ~/bin/phing-latest.phar

    Buildfile: /Users/ceford/git/gitdemo/j4xdemos-mod-debugme/build.xml

    mod_debugme > main:

          [zip] Nothing to do: /Users/ceford/zips/mod_debugme.zip is up to date.

    BUILD FINISHED

    Total time: 0.1031 seconds

     *  Terminal will be reused by tasks, press any key to close it.
```

Mohou se zobrazit nesrozumitelná chybová hlášení. Nejpravděpodobnější
příčinou jsou neplatné cesty ke složkám v souboru *build.xml* nebo skutečnost,
že složka nebyla vytvořena. Jen další druh problému, který je třeba odladit!

## Ladění

První chybu byste měli být schopni opravit kontrolou kódu. Složitější
problémy vyžadují procházení kódu krok za krokem pomocí ladicího programu.
To vám umožní kontrolovat proměnné a ověřit, zda obsahují očekávané hodnoty,
například při předávání argumentů funkcím knihovny.

### Nastavení *php.ini*

Chcete-li nastavit ladění pomocí Xdebugu, musíte na začátek souboru
*php.ini* přidat několik položek.
```ini
    zend_extension="xdebug.so"
    xdebug.mode="debug"
    xdebug.client_port=9003
    xdebug.start_with_request = yes
```

Po uložení všech změn restartujte server Apache.

### Přidání okna webu

Složka rozšíření obsahuje jen několik souborů, tedy ***zdrojové soubory***
souborů nainstalovaných na vašem webu. Ladění za běhu zahrnuje nastavení
bodů přerušení v souborech vašeho ***webu***, takže k těmto souborům
potřebujete přístup. Ke svému pracovnímu prostoru můžete přidat složku
webu pomocí nabídky *File / Add Folder to Workspace...*. Existuje však
velmi dobrá šance, že nakonec provedete změny v souborech webu místo ve
zdrojových souborech. Proto je pravděpodobně nejlepší otevřít pro ladění
samostatné okno VS Code.

- **Otevření nového okna:** V nabídce VS Code vyberte *File / New Window*
  a vyberte složku obsahující váš web Joomla.
- **Otevření složky:** V nově otevřeném okně vyberte v nabídce VS Code
  položku *File / Open Folder...*. Vyhledejte složku vašeho webu a vyberte
  ji. V primárním postranním panelu by se měl zobrazit seznam všech souborů
  vašeho webu Joomla.

### Konfigurace spuštění

Aby ladění ve VS Code skutečně fungovalo, potřebujete konfiguraci spuštění.
V kořenové složce svého webu vytvořte složku s názvem *.vscode* (všimněte
si úvodní tečky), která bude obsahovat soubor s názvem *launch.json* s
následujícím obsahem:
```json
    {
        "configurations": [
            {
                "name": "Listen for XDebug",
                "type": "php",
                "request": "launch",
                "hostname": "0.0.0.0",
                "port": 9003,
                "stopOnEntry": true,
                "pathMappings": {
                    "/Users/ceford/Sites/j421rc2": "${workspaceFolder}"
                }
            }
        ]
    }
```

Nezapomeňte v tomto příkladu nahradit položku pathMappings skutečnou
hodnotou pathMappings na svém webu. Položka stopOnEntry pozastaví provádění
na úplně prvním řádku spuštěného kódu PHP.

### Ladění *mod_debugme*

Nyní jste připraveni najít a opravit chyby v nainstalovaném modulu.

- **Najděte kód modulu:** Najděte první chybu na řádku 16 v souboru
  JROOT/modules/mod_debugme/mod_debugme.php.
- **Nastavte bod přerušení:** Klikněte do prostoru vlevo od čísla 16. Když
  najedete kurzorem, objeví se světle červená tečka a po kliknutí se zbarví
  sytě červeně, což označuje nastavení bodu přerušení.
- **Spusťte ladění:** V nabídce VS Code vyberte *Run / Start Debugging*.
  V prohlížeči znovu načtěte své stránky. Okno VS Code by se mělo znovu
  objevit a kód by měl být zastaven na prvním řádku souboru *index.php*
  webu. V horní části obrazovky jsou ikony pro ovládání procesu ladění.
  Měly by být srozumitelné samy o sobě. Pokud ne, vyhledejte jejich význam
  v nápovědě / dokumentaci VS Code.
- **Pokračujte:** Vyberte tlačítko pokračování – kód se spustí až k vašemu
  prvnímu bodu přerušení. Prohlédněte si kód a zjistěte, v čem je problém.
- **Najetí kurzorem:** Když najedete kurzorem na proměnnou, které byla
  přiřazena hodnota, zobrazí se malý tooltip se shrnutím atributů této
  proměnné. U proměnných, kterým nebyly přiřazeny hodnoty, se tooltip
  nezobrazí.
- **Proměnné:** Levý sloupec obsahuje další informace o stavu kódu
  v bodě přerušení. Je jich příliš mnoho na to, abychom se jim zde věnovali.
  Prozkoumejte je podle potřeby!
- **Ukončení ladění:** Pravděpodobně bude nejlepší vybrat ikonu Pokračovat,
  jinak se webová stránka zobrazí prázdná. Můžete také použít tlačítko
  Zastavit nebo nabídku Run / Stop Debugging.

### Oprava chyby

**Nezapomeňte:** Neopravujte chybu v kódu webu! Opravte ji ve
zdrojovém kódu!

Opravte zdrojový kód a poté použijte *Terminal / Run Build Task...*.

Restartujte ladění.

### Tipy

Několik méně zřejmých problémů:

- Opravíte první chybu, ale na tomto řádku stále dochází k pádu. Podívejte se
  do souboru mod_debugme.xml, kde je definováno umístění zdrojového kódu
  tříd s obory názvů. Po opravě zdrojového kódu je třeba znovu nainstalovat
  soubor ZIP nebo odstranit soubor *administrator/cache/autoload_psr4.php*.
  Pokud soubor chybí, Joomla jej znovu sestaví ze souborů manifestu. Pokud
  však obsahuje nesprávnou nebo chybějící položku, nebude opravena, dokud
  rozšíření znovu nenainstalujete.
- Někdy je třeba nastavit bod přerušení několik řádků před řádkem, kde
  dojde k chybě, zejména pokud chcete zkontrolovat hodnoty předávané
  voláním funkcí.
- Tabulka *xxx.yyy\\debugme* neexistuje. Ano, kód pro vytvoření tabulky
  při instalaci a její odstranění při odinstalaci nebyl nikdy vytvořen.
  Budete muset v phpMyAdmin spustit dotaz SQL s použitím obsahu souboru
  *mod\\debugme.sql*. Nezapomeňte změnit *\#\\* v názvech tabulek
  na prefix své databáze. A pokud stále dochází k chybě, zkontrolujte název
  tabulky v kódu.

## Snímek obrazovky

Po opravě všeho můžete vidět například toto:

![zobrazení webu laděného modulu ve vscode](../../../en/images/test-installations/visual-studio-code-primer/03-vscode-primer-debugme-fixed.png)

Dny dortů?

## Reference

Dokumentace Joomly!: [Visual Studio Code](https://docs.joomla.org/Visual_Studio_Code) se také věnuje konfiguraci dalších nástrojů, například CodeSnifferu a PHPUnit.

*Přeložil openai.com*