<!--
{
    "source": "https://jdocmanual.org/",
    "title": "Prost\u0159ed\u00ed Joomla",
    "description": "Na\u010dt\u011bte funk\u010dn\u00ed instalaci Joomla do sv\u00e9ho prohl\u00ed\u017ee\u010de p\u0159ibli\u017en\u011b za minutu a prozkoumejte jej\u00ed backendov\u00e9 a frontendov\u00e9 funkce. ",
    "author": ""
}
-->

[Joomla Playground](https://joomla-projects.github.io/joomla-playground/overview/) je aplikace, která umožňuje načíst funkční instalaci Joomla do vašeho prohlížeče přibližně za minutu. Jedná se o rychlý způsob, jak prozkoumat funkce a možnosti Joomla. Doporučené ukázky pro nováčky v Joomla:

- [Ukázkový vícejazyčný web](https://joomla-projects.github.io/joomla-playground/?blueprint=heritage-demo): v angličtině, nizozemštině, němčině, francouzštině a španělštině, s obsahem o světových památkách UNESCO.
- Příklad s průvodcem: vytvořte článek a položku nabídky v [angličtině](https://joomla-projects.github.io/joomla-playground/?blueprint-url=blueprints/tours/en/create-article-and-menu-item.json), [němčině](https://joomla-projects.github.io/joomla-playground/?blueprint-url=blueprints/tours/de/create-article-and-menu-item.json), [španělštině](https://joomla-projects.github.io/joomla-playground/?blueprint-url=blueprints/tours/es/create-article-and-menu-item.json), [francouzštině](https://joomla-projects.github.io/joomla-playground/?blueprint-url=blueprints/tours/fr/create-article-and-menu-item.json), [italštině](https://joomla-projects.github.io/joomla-playground/?blueprint-url=blueprints/tours/it/create-article-and-menu-item.json), [nizozemštině](https://joomla-projects.github.io/joomla-playground/?blueprint-url=blueprints/tours/nl/create-article-and-menu-item.json), [portugalštině](https://joomla-projects.github.io/joomla-playground/?blueprint-url=blueprints/tours/pt/create-article-and-menu-item.json), [brazilské portugalštině](https://joomla-projects.github.io/joomla-playground/?blueprint-url=blueprints/tours/pt-br/create-article-and-menu-item.json).

Zbytek tohoto obsahu je kopií [souboru README projektu Joomla Playground](https://github.com/joomla-projects/joomla-playground/blob/main/README.md). 

## Joomla Playground

Kompletní web Joomla na kartě vašeho prohlížeče: bez serveru, bez instalace, bez účtu. Vyzkoušejte verzi Joomla, otestujte
nápad, něco někomu ukažte a poté to zahoďte, nebo si to ponechte v prohlížeči na později.

**Začněte zde:** <https://joomla-projects.github.io/joomla-playground/>. Tato adresa zobrazuje přehled (na
`/overview/`): ukázky, prohlídky s průvodcem, testování pull requestu a další možnosti. Název v
panelu nástrojů prostředí odkazuje na tuto stránku.

**Otevřít prázdné prostředí:** <https://joomla-projects.github.io/joomla-playground/?new>. Každá adresa s
parametry spustí prostředí.

Po několika sekundách se zobrazí administrace Joomla, kde jste již přihlášeni jako superuživatel. Vše běží ve vašem
prohlížeči: PHP je zkompilováno do WebAssembly a web i jeho databáze jsou uloženy v paměti karty. Na server se
nic neodesílá.

## Ukázky

- **Tester záplat:** <https://joomla-projects.github.io/joomla-playground/?blueprint=patchtester>. Joomla s nainstalovaným
  [Testerem záplat](https://github.com/joomla-extensions/patchtester). Kliknutím na **Fetch Data** načtete z GitHubu otevřené
  pull requesty Joomly a poté kliknutím na **Apply Patch** jeden otestujete. Bez tokenu GitHubu povoluje GitHub 60
  požadavků za hodinu; jedno načtení dat použije přibližně čtyři. Klikněte na **GitHub token…** na panelu nástrojů
  a jeden zadejte: prohlížeč si jej zapamatuje a předá jej Testeru záplat každého nového playgroundu. Použijte token
  s podrobnými oprávněními, který má přístup pouze k veřejným repozitářům (jen pro čtení) a nemá žádná oprávnění,
  protože stránky playgroundu jej mohou číst, včetně pull requestů, které testujete. Token nikdy nevkládejte do blueprintu:
  kdokoli s odkazem jej může přečíst.
- **Testování pull requestu Joomly:** <https://joomla-projects.github.io/joomla-playground/?pr=48831>. Joomla s
  Testerem záplat a na panelu nástrojů odkazem na pull request 48831 a tlačítkem **Apply patch**. Web se otevře
  bez záplaty; tlačítko ji použije a znovu zobrazí stejnou stránku, nyní se změnami. **Revert patch** je opět
  odstraní, takže můžete přepínat mezi stavem před změnou a po ní. Přidejte `&url=` se stránkou, kterou pull request
  mění, např. `?pr=48831&url=/administrator/index.php?option=com_config`. Playground spustí noční sestavení Joomly
  z větve pull requestu (6.3-dev, 6.2-dev nebo 5.4-dev): větev v jejím aktuálním stavu, nikoli její poslední
  vydání. Pokud danou větev nemá, oznámí to. Tester záplat nesestavuje změny JavaScriptu, CSS ani Vue (v
  `media_source`), takže se s ním zobrazí pouze změny PHP, šablon, jazyků a XML.
- **Testování pull requestu, který vyžaduje sestavení:** <https://joomla-projects.github.io/joomla-playground/?pr=48901>.
  U pull requestu se štítkem *NPM Resource Changed* nebo *Composer Dependency Changed* používá playground
  sestavení Joomly z CI namísto Testeru záplat: balíček, který stojí za kontrolou **Download** pull requestu.
  Tlačítko **Apply build** jej aplikuje na web: pouze soubory, které se liší od nočního sestavení, včetně
  sestaveného JavaScriptu a CSS. **Revert build** vrátí původní soubory (změny v databázi zůstanou). CI Joomly
  tyto balíčky uchovává přibližně dva týdny po posledním commitu pull requestu; pokud žádný nemá, playground
  to oznámí a vrátí se k Testeru záplat, stejně jako u pull requestu větve, pro kterou playground nemá
  Joomlu (7.0-dev). Parametr `&method=package` nebo `&method=patchtester` umožňuje zvolit metodu ručně. Balíčky
  pocházejí z artifacts.joomla.org, který potřebuje CORS proxy playgroundu; playground čte pouze soubory, které
  se liší (několik MB z balíčku o velikosti 35 MB). Pull request, který zaostává za svou větví, také vrátí soubory,
  které nahrazuje, do stavu před novějšími commity této větve: stav to uvádí.
- **Vícejazyčný web:** <https://joomla-projects.github.io/joomla-playground/?blueprint=heritage-demo>. Web v
  angličtině, nizozemštině, němčině, francouzštině a španělštině s obsahem o památkách světového dědictví UNESCO
  z [ukázkových dat](https://github.com/ceford/cefjdemos-plg-demodata) Clifforda E. Forda. Spustí se během několika
  sekund z předem sestavené kopie webu. Přidejte `&fresh=1`, chcete-li sledovat, jak jej blueprint sestavuje přímo
  ve vašem prohlížeči: trvá to přibližně 45 sekund a dalších zhruba 60 sekund trvá vytvoření indexu Chytrého hledání,
  zatímco se již můžete rozhlížet.
- **Webové odkazy:** <https://joomla-projects.github.io/joomla-playground/?blueprint=weblinks>. Joomla s
  nainstalovanou komponentou [Weblinks](https://github.com/joomla-extensions/weblinks), která slouží k vytvoření
  adresáře odkazů a dříve byla součástí Joomly. Otevře se na jejím seznamu v administraci.
- **Průvodcovské prohlídky Uživatelské příručky:** tutoriály z [Uživatelské příručky Joomly](https://guide.joomla.org/tutorials)
  jako průvodcovské prohlídky. Každý odkaz otevře playground v jazyce prohlídky a prohlídka se spustí sama.
  Prohlídka ukazuje cestu ke každé stránce prostřednictvím nabídky a čeká, až provedete každý krok. Všech 34 tutoriálů
  kapitol 2 až 12 v angličtině, němčině, španělštině, francouzštině, italštině, nizozemštině, portugalštině a
  brazilské portugalštině najdete v [seznamu prohlídek](https://github.com/joomla-projects/joomla-playground/blob/main/web/public/blueprints/tours/README.md).
  Například:
  - *Vytvoření článku a položky nabídky:* [English](https://joomla-projects.github.io/joomla-playground/?blueprint-url=blueprints/tours/en/create-article-and-menu-item.json), [Deutsch](https://joomla-projects.github.io/joomla-playground/?blueprint-url=blueprints/tours/de/create-article-and-menu-item.json), [Español](https://joomla-projects.github.io/joomla-playground/?blueprint-url=blueprints/tours/es/create-article-and-menu-item.json), [Français](https://joomla-projects.github.io/joomla-playground/?blueprint-url=blueprints/tours/fr/create-article-and-menu-item.json), [Italiano](https://joomla-projects.github.io/joomla-playground/?blueprint-url=blueprints/tours/it/create-article-and-menu-item.json), [Nederlands](https://joomla-projects.github.io/joomla-playground/?blueprint-url=blueprints/tours/nl/create-article-and-menu-item.json), [Português](https://joomla-projects.github.io/joomla-playground/?blueprint-url=blueprints/tours/pt/create-article-and-menu-item.json), [Português do Brasil](https://joomla-projects.github.io/joomla-playground/?blueprint-url=blueprints/tours/pt-br/create-article-and-menu-item.json).
  - *Vícejazyčný web: Přidání jazyka* (přidá španělštinu na web v angličtině a nizozemštině):
    [English](https://joomla-projects.github.io/joomla-playground/?blueprint-url=blueprints/tours/en/multilingual-site-add-a-language.json).

  Blueprinty se nacházejí v [web/public/blueprints/tours/](https://github.com/joomla-projects/joomla-playground/blob/main/web/public/blueprints/tours/), jeden adresář pro každý jazyk. Také
  provádějí tři změny v pluginu Joomla Řízené prohlídky: prohlídka se znovu nespustí uvnitř dialogových oken, jako je
  *Typ položky nabídky*, prohlídka dřívějšího playgroundu na stejné kartě nebude pokračovat uprostřed a dialogová okna editoru
  a *Náhled* Joomly se zobrazí nad překryvnou vrstvou prohlídky, takže na ně lze kliknout.

## Přihlášení

Playground vás do administrace přihlásí automaticky. Pokud se odhlásíte nebo se chcete přihlásit na frontendu:
- **Uživatelské jméno:** `admin`
- **Heslo:** pro každý playground je jiné. Zobrazuje se na panelu nástrojů (vlevo nahoře, „Superuživatel: admin / …“) a
  také v přihlašovacím formuláři. Uložený web si své heslo zachovává.

Relace trvá 4 hodiny (výchozí nastavení Joomly je 15 minut); toto nastavení můžete změnit v části Systém > Globální
nastavení > Systém > Doba trvání relace.

## Používání playgroundu

Panel nástrojů nad webem:

| Tlačítko | Co dělá |
|---|---|
| **Web** / **Administrátor** | Zobrazí webovou část nebo administraci webu. |
| **Nový** | Spustí nový prázdný playground. |
| **Začít znovu** | Zahodí tento playground a začne znovu ze stejného odkazu (a blueprintu). |
| **Uložit…** | Uloží tento playground ve vašem prohlížeči pod názvem. Od této chvíle se změny ukládají průběžně. |
| **Moje weby** | Otevře, přejmenuje nebo odstraní uložené weby. |
| **Pošta** | Zprávy odeslané webem. Zde se zachytí, ale nedoručí: vyzkoušejte obnovení hesla nebo kontaktní formulář. |
| **Exportovat** | Stáhne celý web jako soubor zip. |
| **Importovat…** | Spustí playground z takového souboru zip, například z takového, který vám někdo poslal. |
| **Token GitHubu…** | V nástroji Patch Tester token GitHubu, který si v něm prohlížeč pamatuje (viz výše uvedený Patch Tester). |

Vpravo:
- **Joomla** přepíná verzi Joomly (6.3-dev, 6.2-dev, 6.2, 5.4-dev nebo 5.4): spustí se nový dočasný playground
  s touto verzí. Verze `-dev` jsou noční sestavení větví Joomly. 6.3-dev je vývojová větev: další
  minoritní verze, pro kterou je určena většina pull requestů. 6.2-dev a 5.4-dev jsou větve vydaných verzí s
  opravami pro jejich další opravnou verzi. Playground převezme nové noční sestavení ve dnech, kdy se větev změnila,
  a po každém vydání se posune dál (po 6.3.0 následuje 6.4-dev). Uložený web si zachová verzi, se kterou byl vytvořen.
- **PHP** přepíná verzi PHP (8.3, 8.4 nebo 8.5): uložený web se s ní znovu otevře, dočasný playground se znovu spustí
  ze stejného odkazu.
- Jméno a heslo superuživatele. Umístěním kurzoru nad databázový ovladač
  zobrazíte časy.

**Dočasný, nebo uložený?**
- Nový playground je dočasný: po opětovném načtení stránky nebo zavření karty se zahodí.
- Po kliknutí na **Uložit…** se v adresním řádku zobrazí `?site=<name>`. Tato adresa web znovu otevře i po opětovném načtení nebo
  restartování prohlížeče a web se zobrazí v části **Moje weby**.
- Uložený web zůstává pouze v tomto prohlížeči (v jeho privátním úložišti pro tento web). Pomocí **Exportovat** web
  přenesete do jiného prohlížeče nebo počítače, případně si jeho kopii uložíte jinde.
- Uložený web může být současně otevřený pouze v jedné kartě.

**Je dobré vědět**
- Používejte aktuální prohlížeč Chrome, Edge nebo jiný prohlížeč založený na Chromiu; Firefox a Safari zatím nejsou testovány.
- **Jazyky:** Funkce Systém > Instalovat jazyky funguje. Playground již obsahuje akreditované jazykové balíčky, takže
  instalace trvá několik sekund. `?language=nl-NL` spustí playground v tomto jazyce (viz níže).
- Web přistupuje k internetu prostřednictvím vašeho prohlížeče, takže odpovídají pouze servery, které povolují požadavky z jiných webů
  (CORS). Instalace rozšíření z adres URL nebo jejich aktualizace většinou nefunguje: stáhněte soubor zip a použijte
  Systém > Instalovat > Rozšíření > **Nahrát soubor balíčku**. Odkaz nebo blueprint může instalovat rozšíření z hostitelů,
  které to povolují (viz níže).
- Doručená pošta uchovává zprávy, dokud stránku znovu nenačtete.
- Každá karta je samostatný playground s vlastním webem a databází.
- Vymazáním dat webu v prohlížeči pro tuto adresu odstraníte uložené weby.

## Nastavení playgroundu pomocí odkazu

Odkaz může určit, jak má nový playground vypadat. Přidejte do adresy tyto parametry:

| Parametr | Příklad | Co dělá |
|---|---|---|
| `joomla` | `?joomla=5.4` | Verze Joomly: 6.2 (výchozí) nebo 5.4; funguje také `5`. `?joomla=dev` (nebo `6.3-dev`) je vývojová větev; `6.2-dev` a `5.4-dev` jsou noční sestavení větví vydaných verzí |
| `php` | `?php=8.3` | Verze PHP: 8.3, 8.4 (výchozí) nebo 8.5 |
| `url` | `?url=/index.php` | Stránka, která se otevře jako první; výchozí je `/administrator/` |
| `login` | `?login=no` | Spustit bez přihlášení |
| `extension` | `?extension=https://example.org/mod_hello.zip` | Nainstalovat balíček rozšíření (lze opakovat) |
| `language` | `?language=nl-NL` | Nainstalovat daný jazyk a nastavit jej jako výchozí pro web i administraci |
| `blueprint-url` | `?blueprint-url=https://example.org/blueprint.json` | Nastavit web pomocí blueprintu |
| `blueprint` | `?blueprint=heritage-demo` | Nastavit web pomocí jednoho z vlastních blueprintů playgroundu (z jeho předem sestavené kopie, pokud ji má) |
| `fresh` | `?blueprint=heritage-demo&fresh=1` | Spustit blueprint, i když existuje předem sestavená kopie |
| `pr` | `?pr=48831` | Otestovat pull request joomla-cms: Patch Tester a tlačítko pro jeho použití a vrácení; u pull requestu, který vyžaduje sestavení, místo toho sestavení Joomly z jejího CI |
| `method` | `?pr=48901&method=package` | Jak se testuje `pr`: `package` (sestavení Joomly z jejího CI) nebo `patchtester` |

**Blueprint** je malý soubor JSON s kroky pro nastavení webu. Lze jej také vložit přímo do adresy
za znak `#`. Například tento nainstaluje ukázková data blogu Joomly, přejmenuje web a otevře
veřejnou část:

```json
{
  "preferredVersions": { "joomla": "6.2", "php": "8.4" },
  "landingPage": "/index.php",
  "steps": [
    { "step": "importSampleData" },
    { "step": "setGlobalConfig", "values": { "sitename": "My demo" } }
  ]
}
```

Kroky:

| Krok | Vlastnosti | Co dělá |
|---|---|---|
| `installExtension` | `url` | Nainstaluje balíček rozšíření (zip) |
| `enableExtension` | `element`, `type`, `folder`, `client`, `params` | Aktivuje rozšíření a nastaví jeho možnosti, např. `{"element": "debug", "type": "plugin", "folder": "system"}` |
| `importSampleData` | `type` (výchozí `blog`), `group`, `query` | Nainstaluje ukázková data Joomly nebo data pluginu, který funguje podobně |
| `setGlobalConfig` | `values` | Nastaví možnosti globální konfigurace (vlastnosti souboru `configuration.php`) |
| `setSiteLanguage` | `language`, `administrator` | Nastaví jazyk jako výchozí (jeho balíček se v případě potřeby nainstaluje) |
| `runSql` | `sql` | Spustí příkazy SQL (syntaxe MySQL; `#__` je prefix tabulek) |
| `runPHP` | `code` | Spustí kód PHP v kořenové složce webu |
| `writeFile` | `path`, `data` | Zapíše soubor do webu |
| `unzip` | `url`, `to` | Rozbalí zip do webu |
| `login` | | Přihlásí se jako superuživatel (provádí se ve výchozím nastavení) |
| `installLanguage` | `language`, `publish` | Nainstaluje jazyk a zveřejní jeho obsahový jazyk |
| `addModule` | `module`, `title`, `position`, `client`, `params`, `language` | Zveřejní modul na všech stránkách |
| `addArticle` | `title`, `text`, `category`, `language`, `featured` | Přidá zveřejněný článek |
| `addUserGroup` | `title`, `parent` | Přidá uživatelskou skupinu |
| `disableExtension` | `element`, `type`, `folder`, `client` | Deaktivuje rozšíření |
| `indexSmartSearch` | | Sestaví index inteligentního vyhledávání stejně jako jeho tlačítko Indexovat |

Každý krok může obsahovat `"background": true`: poté se spustí po připravení playgroundu, zatímco jej používáte, a
panel nástrojů zobrazuje jeho průběh.

Stahování (`extension`, `installExtension`, `unzip`) vyžaduje hostitele, který je povoluje (hlavičky CORS), například
GitHub Pages nebo raw.githubusercontent.com; stahování vydání na GitHubu je nepovoluje. Adresy URL v blueprintu jsou relativní
vůči blueprintu. Pokud krok selže, playground se přesto spustí a panel nástrojů zobrazí chybu.

## Umístění exportovaného webu na server

Export (**Export** na panelu nástrojů) je kompletní web Joomla běžící na SQLite s databázovým ovladačem playgroundu
a databází v `data/joomla.sqlite`. Běží na běžném webovém serveru PHP bez MySQL.
To je vhodné pro demonstrační nebo testovací web. Samotná Joomla SQLite nepodporuje, takže pro skutečný web jej přesuňte na MySQL.

Potřebujete PHP 8.3 nebo novější s `pdo_sqlite`.

1. **Rozbalte** export do kořenového adresáře webu.
2. **Upravte soubor `configuration.php`:**
   - `$live_site = '';`
   - `$tmp_path` a `$log_path`: úplné cesty k adresářům `tmp` a `administrator/logs` na serveru;
   - `$secret`: nový náhodný řetězec. Playground ho má stejný v každém playgroundu.
3. **Chraňte databázi.** `data/joomla.sqlite` obsahuje celý web včetně hashů hesel. Na Apache ji blokuje
   `data/.htaccess`. Na nginx přidejte pravidlo, které zakáže `/data/`, nebo soubor přesuňte mimo kořenový adresář webu
   a v `configuration.php` nastavte `$db` na jeho cestu. PHP musí mít možnost zapisovat do souboru *i* do složky `data`.
4. **Nastavte nové heslo** pro uživatele Super User. Heslo playgroundu bylo veřejně uvedeno na jeho panelu nástrojů:

   ```bash
   php cli/joomla.php user:reset-password --username=admin
   ```

Volitelně odstraňte certifikát playgroundu ze souboru
`libraries/vendor/composer/ca-bundle/res/cacert.pem`: blok mezi dvěma řádky „Joomla Playground CA“.
Jeho privátní klíč je pryč, takže nepředstavuje žádné riziko, a další aktualizace Joomly soubor stejně nahradí.

## Spuštění vlastní kopie

Playground je statický web: jednou jej sestavte a hostujte na libovolném webovém serveru s HTTPS, například na GitHubu
Pages. Postup sestavení, lokálního spuštění a testy najdete v [docs/DEVELOPMENT.md](https://github.com/joomla-projects/joomla-playground/blob/main/docs/DEVELOPMENT.md).

## Jak to funguje a co bude dál

- [docs/REPORT.md](https://github.com/joomla-projects/joomla-playground/blob/main/docs/REPORT.md): jak to funguje, co bylo vyzkoušeno a změřeno.
- [docs/PLAN.md](https://github.com/joomla-projects/joomla-playground/blob/main/docs/PLAN.md): co bude následovat, například volba verzí Joomly a PHP, instalace
  rozšíření z URL a blueprinty, které nastaví web.

Je srovnatelný s [WordPress Playground](https://wordpress.org/playground/), jehož běhové prostředí PHP ve WebAssembly
využívá.

## Licence

GNU General Public License verze 2 nebo novější, stejně jako Joomla a WordPress Playground.

## Poděkování

Playground běží na kódu komunity WordPressu, který je stejně jako Joomla licencován pod GPL-2.0-or-later. Samotný WordPress
(jádro, pluginy ani šablony) není použit.

- **[`@php-wasm`](https://github.com/WordPress/wordpress-playground)** (WordPress Playground, npm, verze
  3.1.60): PHP zkompilované do WebAssembly, běhové prostředí, na kterém celý playground stojí.

  | Balíček | Použití |
  |---|---|
  | `@php-wasm/web-8-3`, `-8-4`, `-8-5` | Zkompilované binární soubory PHP s jejich rozšířeními a daty ICU |
  | `@php-wasm/web` | Načítání PHP v prohlížeči a síťový přístup PHP prostřednictvím `fetch()` (`tcpOverFetch`) |
  | `@php-wasm/universal` | Třída `PHP`, `PHPRequestHandler` (požadavek se stane spuštěním PHP), `setPhpIniEntries` |
  | `@php-wasm/fs-journal` | Zaznamenávání změn souborů pro uložení webu jako malého snímku |
  | `@php-wasm/util` | Zachytávání `sendmail` pro schránku Mail |
  | `@php-wasm/node` | Spouštění Joomly s PHP ve WebAssembly v Node pro integrační testy |

  Spolu s nimi jsou jako závislosti dodávány další balíčky, například `@php-wasm/web-service-worker` a `@php-wasm/logger`.
- **[`WP_MySQL_On_SQLite`](https://github.com/WordPress/sqlite-database-integration)** (`wordpress/mysql-on-sqlite`,
  Composer, verze 3.1.1): emulace MySQL nad SQLite v čistém PHP. Výchozí databázový ovladač `mysqlonsqlite`
  je na něm postaven, takže Joomla spouští svůj kód MySQL a instalační SQL beze změn.

Napsáno pro tento playground, ačkoli několik částí vychází z nápadů WordPress Playground: stránka, pracovník PHP
a service worker; blueprinty (ve tvaru Blueprints v1 WordPressu s vlastními kroky Joomly); proxy CORS;
oba databázové ovladače Joomly, převodník schématu a sestavení balíčků.

Demonstrační data vícejazyčné ukázky vytvořil Clifford E Ford
([plugin](https://github.com/ceford/cefjdemos-plg-demodata), [modul](https://github.com/ceford/cefjdemos-mod-demodata)).

*Přeloženo společností openai.com*