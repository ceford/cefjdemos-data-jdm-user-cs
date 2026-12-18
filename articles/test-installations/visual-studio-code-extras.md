<!--
{
    "source": "https://docs.joomla.org/Visual_Studio_Code",
    "title": "Dopl\u0148ky Visual Studio Code",
    "description": " ",
    "author": ""
}
-->

## Úvod

[Visual Studio Code](https://code.visualstudio.com/) je editor zdrojového kódu 
vyvinutý společností Microsoft pro Windows, Linux a macOS (včetně Maců s čipy M1). Zahrnuje 
podporu ladění, integrované ovládání Git a GitHubu, zvýrazňování syntaxe, inteligentní 
doplňování kódu, úryvky kódu a refaktoring kódu.

Hlavní vlastností editoru je jeho rozšiřitelnost a obrovská kolekce rozšíření spravovaných 
uživateli i samotnou společností Microsoft.

Jako obecný úvod slouží tato prezentace na téma
<a href="https://www.renekreijveld.nl/slides/juglondon/vscode.pdf"
rel="nofollow noreferrer noopener">Vývoj Joomly pomocí Visual Studio
Code (PDF, 1 MB)</a>, jejímž autorem je René Kreijveld, vývojář Joomly ze společnosti Destiny B.V. Joomla User
Group London, 16. března 2021.

Na této stránce uvádíme seznam doporučených rozšíření pro konfiguraci
VSCode s podporou PHP a Joomly.

Toto je seznam rozšíření pro podporu PHP ve VSCode:

- **PHP Debug** <a
  href="https://marketplace.visualstudio.com/items?itemName=felixfbecker.php-debug"
  rel="nofollow noreferrer noopener">felixfbecker.php-debug</a>. Podpora ladění
  PHP pomocí XDebug.
- **phpcs** <a
  href="https://marketplace.visualstudio.com/items?itemName=ikappas.phpcs"
  rel="nofollow noreferrer noopener">ikappas.phpcs</a>. PHP CodeSniffer
  pro Visual Studio Code.
- **PHP Intelephense** <a
  href="https://marketplace.visualstudio.com/items?itemName=bmewburn.vscode-intelephense-client"
  rel="nofollow noreferrer noopener">bmewburn.vscode-intelephense-client</a>.
  Inteligence pro kód PHP ve Visual Studio Code. Alternativa: *PHP
  IntelliSense* <a
  href="https://marketplace.visualstudio.com/items?itemName=felixfbecker.php-intellisense"
  rel="nofollow noreferrer noopener">felixfbecker.php-intellisense</a>
- **PHPUnit** <a
  href="https://marketplace.visualstudio.com/items?itemName=emallin.phpunit"
  rel="nofollow noreferrer noopener">emallin.phpunit</a>. Spouštění testů PHPUnit
  z VSCode.
- **phpfmt** <a
  href="https://marketplace.visualstudio.com/items?itemName=kokororin.vscode-phpfmt"
  rel="nofollow noreferrer noopener">kokororin.vscode-phpfmt</a>. Chybějící
  rozšíření phpfmt pro Visual Studio Code. Formátovač phpfmt dokáže
  v případě potřeby analyzovat a formátovat dokonce i soubor PHP verze 4.
- **php cs fixer** <a
  href="https://marketplace.visualstudio.com/items?itemName=junstyle.php-cs-fixer"
  rel="nofollow noreferrer noopener">junstyle.php-cs-fixer</a>: V případě
  volby <a href="https://www.php-fig.org/psr/psr-2/"
  rel="nofollow noreferrer noopener">PSR-2: Příručka stylu kódování</a>. Rozšíření
  PHP CS Fixer pro VS Code, formátovač PHP, nástroj pro
  zkrášlení kódu PHP, formátování HTML.
- **PHP Namespace Resolver** <a
  href="https://marketplace.visualstudio.com/items?itemName=MehediDracula.php-namespace-resolver"
  rel="nofollow noreferrer noopener">MehediDracula.php-namespace-resolver</a>:
  PHP Namespace Resolver dokáže importovat a rozbalit vaši třídu. Importované
  třídy můžete také seřadit podle délky řádku nebo abecedně.
- **PHP Phan (Analyzer)** <a
  href="https://marketplace.visualstudio.com/items?itemName=TysonAndre.php-phan"
  rel="nofollow noreferrer noopener">tysonandre.php-phan</a>. Phan –
  statický analyzátor pro PHP minimalizující počet falešně pozitivních výsledků.
- **phpmd** <a
  href="https://marketplace.visualstudio.com/items?itemName=linyang95.phpmd"
  rel="nofollow noreferrer noopener">linyang95.phpmd</a>. Rozšíření VS Code
  pro PHP používající phpmd.

Protokol Git je ve VSCode nativně podporován. Existují však rozšíření pro
zlepšení správy kódu a repozitářů. Toto je seznam doporučených rozšíření pro
tento účel:

- **Git History** <a
  href="https://marketplace.visualstudio.com/items?itemName=donjayamanne.githistory"
  rel="nofollow noreferrer noopener">donjayamanne.githistory</a>: Historie
  Gitu, vyhledávání a další funkce (včetně git log).
- **GitHub** <a
  href="https://marketplace.visualstudio.com/items?itemName=KnisterPeter.vscode-github"
  rel="nofollow noreferrer noopener">KnisterPeter.vscode-github</a>:
  Toto rozšíření vscode se integruje s GitHubem.
- **GitHub Pull Requests and Issues** <a
  href="https://marketplace.visualstudio.com/items?itemName=GitHub.vscode-pull-request-github"
  rel="nofollow noreferrer noopener">GitHub.vscode-pull-request-github</a>:
  Kontrolujte a spravujte své žádosti o začlenění a problémy na GitHubu přímo ve VS
  Code
- **gitignore** <a
  href="https://marketplace.visualstudio.com/items?itemName=codezombiech.gitignore"
  rel="nofollow noreferrer noopener">codezombiech.gitignore</a>: Rozšíření
  pro Visual Studio Code, které vám pomáhá pracovat se soubory
  .gitignore.
- **Visual Studio Code Commitizen Support** <a
  href="https://marketplace.visualstudio.com/items?itemName=KnisterPeter.vscode-commitizen"
  rel="nofollow noreferrer noopener">KnisterPeter.vscode-commitizen</a>:
  Toto rozšíření vscode přidává podporu pro Commitizen.

Toto je seznam rozšíření pro podporu Joomly ve VSCode:

- **Joomla Snippets** <a
  href="https://marketplace.visualstudio.com/items?itemName=AnibalSanchez.vs-code-joomla-snippets"
  rel="nofollow noreferrer noopener">anibalsanchez.vs-code-joomla-snippets</a>.
  Snippety pro Joomla. Včetně snippetů pro Joomla 3.x a Joomla 4.
- **PHP Getters & Setters** <a
  href="https://marketplace.visualstudio.com/items?itemName=phproberto.vscode-php-getters-setters"
  rel="nofollow noreferrer noopener">phproberto.vscode-php-getters-setters</a>.
  Vytváření PHP getterů a setterů z vlastností tříd.

Toto je seznam rozšíření pro podporu vzdáleného vývoje přes SSH:

- **Remote - SSH** <a
  href="https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-ssh"
  rel="nofollow noreferrer noopener">ms-vscode-remote.remote-ssh</a>:
  Rozšíření Remote - SSH umožňuje používat libovolný vzdálený počítač se
  serverem SSH jako vývojové prostředí. To může výrazně zjednodušit
  vývoj a řešení problémů v celé řadě situací. Další informace:
  <a href="https://code.visualstudio.com/docs/remote/ssh-tutorial"
  rel="nofollow noreferrer noopener">Vzdálený vývoj přes SSH</a>
- **Live Share** <a
  href="https://marketplace.visualstudio.com/items?itemName=MS-vsliveshare.vsliveshare"
  rel="nofollow noreferrer noopener">MS-vsliveshare.vsliveshare</a>:
  Visual Studio Live Share umožňuje společně s ostatními v reálném čase
  upravovat kód a ladit, bez ohledu na to, jaké programovací jazyky
  používáte nebo jaké typy aplikací vytváříte. Umožňuje okamžitě
  (a bezpečně) sdílet aktuální projekt a podle potřeby také relace
  ladění, instance terminálu, webové aplikace na localhostu, hlasové
  hovory a další obsah!

Toto je seznam užitečných rozšíření, která jsou velmi doporučována pro
usnadnění vývoje:

- **EditorConfig for VS Code** <a
  href="https://marketplace.visualstudio.com/items?itemName=EditorConfig.EditorConfig"
  rel="nofollow noreferrer noopener">editorconfig.editorconfig</a>
  Podpora EditorConfig pro Visual Studio Code
- **change-case** <a
  href="https://marketplace.visualstudio.com/items?itemName=wmaurer.change-case"
  rel="nofollow noreferrer noopener">wmaurer.change-case</a>: Rychlá
  změna velikosti písmen (camelCase, CONSTANT_CASE, snake_case atd.)
  v aktuálním výběru nebo aktuálním slově
- **Project Manager** <a
  href="https://marketplace.visualstudio.com/items?itemName=alefragnani.project-manager"
  rel="nofollow noreferrer noopener">alefragnani.project-manager</a>:
  Pomáhá snadno přistupovat k projektům bez ohledu na to, kde jsou
  umístěny. Už nikdy nepřehlédnete důležité projekty.

## Konfigurace ladění PHP

Rozšíření podporuje nejběžnější konfigurace PHP
<a href="https://xdebug.org/"
rel="nofollow noreferrer noopener">XDebug</a>. Plně integruje všechny
funkce VSCode pro ladění PHP skriptů.

Chcete-li rozšíření nakonfigurovat, navštivte oficiální dokumentaci

Jako ukázková konfigurace ladění ve VSCode je zde běžný soubor
launch.json:

    {
        // Use IntelliSense to learn about possible attributes.
        // Hover to view descriptions of existing attributes.
        // For more information, visit: https://go.microsoft.com/fwlink/?linkid=830387
        "version": "0.2.0",
        "configurations": [

            {
                "name": "Listen for XDebug",
                "type": "php",
                "request": "launch",

                // Server Remote XDebug Port - 9000 is the default XDebug port
                "port": 9000,

                // Server Remote Path -> Local Project Path
                "pathMappings": {
                    "/app/www": "${workspaceRoot}/www"
                }
            },
            {
                "name": "Launch currently open script",
                "type": "php",
                "request": "launch",
                "program": "${file}",
                "cwd": "${fileDirname}",

                // Local XDebug Port - 9000 is the default XDebug port
                "port": 9000
            }
        ]
    }

V souvislosti s konfigurací launch.json, kterou vyžaduje
felixfbecker/vscode-php-debug, jde o konfiguraci samotného PHP
XDebug.

V současné době může vaše vývojové prostředí používat xdebug-2 nebo
xdebug-3. Liší se požadovanými parametry. Pro konfiguraci PHP
XDebug jsou toto nejběžnější nastavení pro php.ini.

### Konfigurace XDebug 2

[XDebug]
    ;;;;;;;;;;;;;;;;;;;
    ; xdebug-2.9.8
    ;;;;;;;;;;;;;;;;;;;
    xdebug.remote_enable = 1
    xdebug.remote_autostart = 1
    ; xdebug.remote_port = 9000

### Konfigurace XDebug 3

[XDebug]
    ;;;;;;;;;;;;;;;;;;;
    ; xdebug-3.0.0
    ; https://xdebug.org/docs/upgrade_guide
    ;;;;;;;;;;;;;;;;;;;
    xdebug.mode = debug
    xdebug.start_with_request = yes
    xdebug.discover_client_host = true
    ; xdebug.client_port = 9000

Chcete-li se dozvědět více o tom, jak XDebug interně funguje při připojení
k editoru, prohlédněte si [dokumentaci](Xdebug 3 — Documentation).

## Konfigurace phpcs

Chcete-li rozšíření nakonfigurovat, navštivte
oficiální dokumentaci.
Rozšíření podporuje nejběžnější konfigurace
<a href="https://pear.php.net/package/PHP_CodeSniffer/"
rel="nofollow noreferrer noopener">PHP_CodeSniffer</a>.

Ve výchozím nastavení obsahuje PHP_CodeSniffer několik standardů kódování. Jakmile
je rozšíření nainstalováno, pracuje se standardem **PSR2**.

        "phpcs.standard": "PSR2",

Chcete-li rozšíření nakonfigurovat tak, aby používalo **Joomla! Coding Standards**,
nainstalujte pravidla podle
oficiální příručky.
Po instalaci **Joomla! Coding Standards** nakonfigurujte uživatelská
nastavení podle této ukázkové konfigurace:

        "phpcs.standard": "/home/YOUR-USER/.../Joomla",

## Konfigurace PHP Intelephense

Chcete-li rozšíření nakonfigurovat, navštivte
dokumentaci Intelephense.
Rozšíření nevyžaduje žádnou další konfiguraci.

VSCode obsahuje základní podporu jazyka PHP. Proto je pravděpodobně
vhodné výchozí podporu zakázat, aby se předešlo konfliktům:

        // Zakázat základní návrhy
        "php.suggest.basic": false,

        // Aktivovat návrhy kódu v komentářích
        "editor.quickSuggestions": { "comments": true },

Alternativou je také velmi oblíbené rozšíření: **PHP
IntelliSense** <a
href="https://marketplace.visualstudio.com/items?itemName=felixfbecker.php-intellisense"
rel="nofollow noreferrer noopener">felixfbecker.php-intellisense</a>
Pokročilé automatické doplňování a podpora refaktoringu pro PHP.

## Konfigurace PHPUnit

Chcete-li rozšíření nakonfigurovat, navštivte dokumentaci vscode phpunit

Rozšíření integruje
<a href="https://phpunit.de/"
rel="nofollow noreferrer noopener">PHP Unit</a> s VSCode, takže všechny
funkce PHP Unit jsou integrovány s VSCode a lze je také
parametrizovat pro další integraci s uživatelským rozhraním.

Toto je ukázková konfigurace rozšíření:

        "phpunit.preferRunClassTestOverQuickPickWindow": true,
        "phpunit.driverPriority": [
            "Path",
            "Command",
            "Composer",
            "Phar",
            "Ssh",
            "GlobalPhpUnit"
        ],

## Konfigurace php cs fixer (pouze pro PSR2)

Chcete-li rozšíření nakonfigurovat, navštivte dokumentaci vscode php cs fixer.
Rozšíření integruje
<a href="https://github.com/FriendsOfPHP/PHP-CS-Fixer"
rel="nofollow noreferrer noopener">PHP-CS-Fixer</a> s VSCode, takže všechny
funkce PHP-CS-Fixer jsou integrovány s VSCode a lze je také
parametrizovat pro další integraci s uživatelským rozhraním.

Chcete-li PHP-CS-Fixer automaticky použít na soubory PHP, nakonfigurujte uživatelská
nastavení takto:

        "[php]": {
            "editor.defaultFormatter": "junstyle.php-cs-fixer",
        },
        "php-cs-fixer.onsave": true,

## Konfigurace PHP Phan (analyzátoru)

Chcete-li rozšíření nakonfigurovat, navštivte
oficiální dokumentaci.
Toto je ukázková konfigurace rozšíření:

        "phan.phpExecutablePath": "/usr/bin/php",
        "phan.analyzedFileExtensions": [
            "php"
        ],

## Konfigurace phpmd

Chcete-li rozšíření nakonfigurovat, navštivte
oficiální dokumentaci.
Rozšíření nevyžaduje žádnou další konfiguraci.

Toto je ukázková konfigurace rozšíření:

        "phpmd.command": "php /home/YOUR-USER/.../phpmd/phpmd.phar",
        "phpmd.rules": "/home/YOUR-USER/.../phpmd-rulesets/phpmd_config.xml",

## Konfigurace EditorConfig pro VS Code

EditorConfig je formát souboru a kolekce zásuvných modulů textových editorů pro
zachování konzistentních stylů kódování mezi různými editory a IDE.

Chcete-li editor nakonfigurovat podle svých preferencí, vytvořte soubor
.editorconfig:

    ; EditorConfig pomáhá vývojářům definovat a udržovat konzistentní
    ; styly kódování mezi různými editory a IDE.

    ; Další informace najdete na http://editorconfig.org.
    root = true

    ; U vlastnosti "end_of_line" vyberte mezi lf nebo rf
    [*]
    charset = utf-8
    end_of_line = lf
    indent_size = 2
    indent_style = space
    insert_final_newline = true
    trim_trailing_whitespace = true

    # editorconfig-tools nedokáže ignorovat dlouhé řetězce ani adresy URL
    max_line_length = null

    [*.html]
    indent_style = tab

    # PSR-2
    # [*.php]
    # indent_size = 4
    # indent_style = space

    # Joomla! Coding Standards
    [*.php]
    indent_size = 4
    indent_style = tab

    [*.md]
    trim_trailing_whitespace = false

    [*.yml]
    indent_style = space
    indent_size = 2

*Přeložil openai.com*