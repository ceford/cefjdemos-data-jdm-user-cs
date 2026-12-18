<!--
{
    "source": "https://docs.joomla.org/https:",
    "title": "Nastaven\u00ed Dockeru",
    "description": " ",
    "author": ""
}
-->

## Nastavení lokálního prostředí Joomla pomocí Dockeru

Ke spuštění Joomla na vašem počítači potřebujete čtyři věci: 
- stažení a konfiguraci webového serveru **Apache** nebo **nginx**, 
- databázovou službu jako **MySQL nebo** **MariaDB**, 
- a samozřejmě potřebujete **PHP** 
- a **Joomla.** 

Aby spolu všechny tyto různé části skutečně komunikovaly, většina z nás spoléhá na balíčky softwaru jako **XAMPP**, **Laragon** nebo **FlyEnv**.

Tradiční nastavení však může snadno vést ke konfliktům portů nebo k databázovým serverům, které se z neznámého důvodu odmítají spustit. Když lokální server havaruje, možná zjistíte, že opakovaně ručně stahujete a znovu instalujete celé weby Joomla jen proto, abyste otestovali jeden PR, a při opravování chyby můžete potenciálně přijít o svou práci. Spotřebovává to cenný čas a opravy jsou obvykle jen dočasnými záplatami.

**Přechod na Docker ([Další informace o Dockeru](https://docs.docker.com/get-started/))** 
S Dockerem můžete
zcela přeskočit ruční konfiguraci. Namísto přímé instalace webových
serverů do počítače jednoduše napíšete jediný soubor s „receptem“.
Docker automaticky stáhne, izoluje a propojí vše na pozadí. Pokud se
něco pokazí, nemusíte celé nastavení instalovat znovu; jednoduše
restartujete kontejner.

V této příručce se naučíte nejjednodušší způsob, jak pomocí Dockeru
spustit lokální prostředí Joomla, abyste mohli trávit méně času
opravováním serverů a více času přispíváním.

### Předpoklady

Než začneme, potřebujete mít nainstalovanou pouze jednu věc: **Docker Desktop**.

- Stáhněte jej z [**docker.com**](https://www.docker.com/) a spusťte
  instalační program
- V systému Windows ponechte zaškrtnutou možnost „Use WSL 2 instead of Hyper-V“ –
  vše bude rychlejší
- Otevřete Docker Desktop a počkejte, dokud se v levém dolním rohu nezobrazí
  zelený stav **Engine running**.

![Docker Desktop](../../../en/images/hosting-local/docker-setup/01-docker-setup-desktop.png)

To je vše.

### Soubor docker-compose.yml

Když potřebujete, aby spolu komunikovalo více služeb – například webový server
(Apache/Nginx), PHP a databáze (MySQL/MariaDB) –, použijete speciální
orchestrační soubor s názvem `docker-compose.yml`. Tento soubor slouží jako
plán vašeho projektu a definuje všechny požadované služby i způsob, jakým
spolupracují. (Oficiální obraz Docker Joomla je ve skutečnosti vytvořen
nad obrazem PHP a Apache. To znamená, že použitím jediného obrazu Joomla
získáte PHP, Apache a Joomla v jednom balíčku.)

Nejprve vytvořte v počítači novou složku pro svůj projekt (například na
ploše vytvořte složku s názvem `joomla-docker`).

Uvnitř této složky vytvořte nový textový soubor a pojmenujte jej přesně takto:

    docker-compose.yml

Otevřete tento soubor v libovolném textovém editoru (například VS Code nebo Poznámkový blok), vložte
následující kód přesně tak, jak je uveden, a soubor uložte:

```
    services:
      joomla:
        image: joomla:latest
        ports:
          - "8080:80"
        environment:
          - JOOMLA_DB_HOST=db
          - JOOMLA_DB_USER=joomla
          - JOOMLA_DB_PASSWORD=joomlapass
          - JOOMLA_DB_NAME=joomladb
        depends_on:
          - db
      db:
        image: mariadb:10.11
        environment:
          - MYSQL_ROOT_PASSWORD=rootpass
          - MYSQL_DATABASE=joomladb
          - MYSQL_USER=joomla
          - MYSQL_PASSWORD=joomlapass
        volumes:
          - db_data:/var/lib/mysql
    volumes:
      db_data:
```

### Spuštění prostředí

Otevřete terminál (nebo v systému Windows PowerShell), přejděte do složky `joomla-docker`
a spusťte:

```
    docker compose up -d
```

Při prvním spuštění Docker stáhne obrazy Joomla a MariaDB, což může v závislosti na rychlosti vašeho
připojení k internetu trvat minutu nebo dvě. Poté je každé další spuštění téměř okamžité,
jak můžete vidět níže.

![Výstup spuštění dockeru v terminálu](../../../en/images/hosting-local/docker-setup/02-docker-setup-terminal-transcript.png)

### Instalační program Joomla

Otevřete prohlížeč a přejděte na `http://localhost:8080`. Měla by se zobrazit
instalační obrazovka Joomla.

![Nastavení názvu webu v instalačním programu Joomla](../../../en/images/hosting-local/docker-setup/03-docker-setup-joomla-installer-sitename.png)

Na první obrazovce vyplňte název webu a údaje správce.

![Přihlašovací údaje v instalačním programu Joomla](../../../en/images/hosting-local/docker-setup/04-docker-setup-joomla-installer-login-data.png)

Když se dostanete na obrazovku **Konfigurace databáze**, právě zde se většina
lidí zasekne:

**Jako název hostitele nezadávejte `localhost`.**

Protože databáze běží ve vlastním kontejneru, Joomla potřebuje název služby
kontejneru – nikoli localhost. Použijte tyto přesné hodnoty:

- **Typ databáze:** MySQLi
- **Název hostitele:** `db`
- **Uživatelské jméno:** `joomla`
- **Heslo:** `joomlapass`
- **Název databáze:** `joomladb`

![Nastavení databáze v instalačním programu Joomla](../../../en/images/hosting-local/docker-setup/05-docker-setup-joomla-installer-database-config.png)

Proklikejte se dále, dokončete instalaci a máte hotovo.

Až skončíte s prací pro daný den, spusťte `docker compose stop`, abyste
pozastavili kontejnery a uvolnili paměť. Příště bude váš web přesně tam,
kde jste jej opustili.

------------------------------------------------------------------------

### Běžné problémy

- **Stránka na adrese localhost:8080 se ihned po spuštění nenačte:** Kontejner
  databáze potřebuje několik sekund k dokončení inicializace. Počkejte 30
  sekund a stránku obnovte.
- **Port 8080 se již používá:** V souboru compose změňte `"8080:80"` na `"8081:80"` a
  přistupujte k webu na adrese `localhost:8081`.
- **Kontejnery se spustily, ale Joomla zobrazuje chybu databáze:** Zkontrolujte,
  že je hodnota Název hostitele v instalačním programu nastavena na `db`, nikoli na `localhost`.

### Tip pro profesionály: Přístup k souborům Joomla pro vývoj

V tuto chvíli váš web Joomla běží, ale skutečné soubory PHP jsou
skryté uvnitř kontejneru Docker. Pokud chcete přispívat do Joomla,
testovat PR nebo psát vlastní pluginy, potřebujete tyto soubory ve svém
počítači, abyste je mohli otevřít ve VS Code nebo ve svém oblíbeném
editoru.

Chcete-li synchronizovat soubory z kontejneru na místní pevný disk,
stačí do sekce `joomla` v souboru `docker-compose.yml` přidat dva řádky
(`volumes: `) a (`- ./site_joomla:/var/www/html`), jak je uvedeno níže:

```yml
services:
  joomla:
    image: joomla:latest
    ports:
      - "8080:80"
    volumes:
      - ./site_joomla:/var/www/html
    # ... (rest of your settings)
```

**Co to dělá:** 

Při příštím spuštění příkazu `docker compose up -d` Docker automaticky
vytvoří složku s názvem `site_joomla` hned vedle souboru compose. Zkopíruje
do této složky celé jádro Joomla (včetně administračního panelu,
komponent a šablon).

![Průzkumník IDE s instalací Joomla v Dockeru](../../../en/images/hosting-local/docker-setup/06-docker-setup-ide-explorer.png)

Jakékoli změny kódu, které v této složce provedete na svém počítači, se
okamžitě projeví v běžícím kontejneru! Nyní jste plně připraveni na lokální
vývoj.

### Bonusový tip 1: Testování konkrétních verzí Joomla a PHP

Při testování PR vás správci často požádají, abyste testovali konkrétní
verze PHP. S XAMPP je downgrade nebo upgrade PHP noční můrou. S Dockerem
to trvá dvě sekundy.

Místo použití `image: `**`joomla:latest`** v souboru
**`docker-compose.yml`** můžete pomocí tagů zadat přesné verze. Pokud
například potřebujete otestovat **Joomla 5.2** na **PHP 8.3**, stačí změnit
tento jeden řádek na: **`image: joomla:5.2-php8.3-apache`**

Spusťte znovu **`docker compose up -d`** a Docker okamžitě vymění vaše
serverové prostředí. Všechny dostupné tagy verzí najdete na
<a href="https://hub.docker.com/_/joomla" class="ng-star-inserted"
target="_blank" rel="noopener" data-hveid="0"
data-ved="0CAAQ_4QMahgKEwjl8vi347CTAxUAAAAAHQAAAAAQkgI">oficiální stránce
Joomla na Docker Hubu</a>.

### Bonusový tip 2: Přidání phpMyAdmin

Pokud přicházíte z **XAMPP**, možná vám chybí vizuální rozhraní pro
prohlížení databáze. **phpMyAdmin** můžete do svého nastavení snadno
přidat přidáním nového **bloku služby** na konec souboru
**`docker-compose.yml`**:

```yml
    phpmyadmin:
        image: phpmyadmin/phpmyadmin:latest
        ports:
          - "8081:80"
        environment:
          - PMA_HOST=db
        depends_on:
          - db
```

Restartujte kontejnery a nyní můžete získat přístup k phpMyAdmin tak, že
ve svém prohlížeči přejdete na **http://localhost:8081**. Jednoduše se
přihlaste pomocí uživatelského jména **`joomla`** a hesla
**`joomlapass`**.

*Přeloženo webem openai.com*

