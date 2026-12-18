<!--
{
    "source": "https://docs.joomla.org/J4.x:Setting_Up_Your_Local_Environment",
    "title": "Nastaven\u00ed lok\u00e1ln\u00edho prost\u0159ed\u00ed",
    "description": " ",
    "author": ""
}
-->

Od verze Joomla! 4 jsme změnili proces vývoje. Již není možné naklonovat
úložiště a mít funkční instalaci Joomla.
Dodržujeme osvědčené postupy a implementujeme proces sestavení CMS.

## Stručný průvodce

Postup nastavení vývojového prostředí závisí na vašem operačním
systému. Nemůžeme vytvořit dokumentaci pro každý operační systém (OS),
použijte prosím svůj oblíbený vyhledávač a najděte návod.

### Potřebné nástroje

1.  PHP – v zásadě stejné jako to, které potřebujete ke spuštění webu Joomla, ale
    potřebujete verzi PHP CLI (rozhraní příkazového řádku). (Viz
    stránku [Konfigurace serveru LAMPP pro vývoj v PHP](https://docs.joomla.org/Special:MyLanguage/Configuring_a_LAMPP_server_for_PHP_development "Special:MyLanguage/Configuring a LAMPP server for PHP development").)
2.  Composer – pro správu závislostí Joomla v PHP. Nápovědu k instalaci
    Composeru najdete v dokumentaci
    na adrese <a href="https://getcomposer.org/doc/00-intro.md" class="external free"
    target="_blank"
    rel="nofollow noreferrer noopener">https://getcomposer.org/doc/00-intro.md</a>.
3.  Node.js – pro kompilaci souborů JavaScriptu a SASS Joomla. Nápovědu k instalaci Node.js
    najdete v pokynech dostupných
    na adrese <a href="https://nodejs.org/en/" class="external free" target="_blank"
    rel="nofollow noreferrer noopener">https://nodejs.org/en/</a>. Poznámka:
    k instalaci Joomla budete potřebovat NodeJS 12 nebo vyšší.
4.  Git – pro správu verzí.

### Kroky k nastavení lokálního prostředí

1.  Naklonujte úložiště
2.  Přepněte se na větev nejnovější verze.
3.  Ze základního adresáře gitového úložiště spusťte `composer install`
    (composer = správce balíčků pro PHP). (Pokud nemáte lokálně
    nainstalované PHP-LDAP a nepotřebujete ho, můžete přidat
    *--ignore-platform-reqs*.)
4.  Ze základního adresáře gitového úložiště spusťte `npm ci`
    (npm = správce balíčků pro JavaScript, parametr „ci“
    znamená „čistá instalace“).
    (Poznámka: pro tento příkaz potřebujete npm 10.1.0 nebo vyšší.
    Spuštěním `npm install -g npm@lts` aktualizujete svou verzi npm na
    verzi LTS.)

Uživatelé Linuxu a OSX mohou nastavit následující alias bash vložením
následujícího obsahu do souboru *~/.bashrc*:

```
    alias jclean="rm -rf administrator/templates/atum/css; \
    rm -rf templates/cassiopeia/css; \
    rm -rf administrator/templates/system/css; \
    rm -rf templates/system/css; \
    rm -rf media/; \
    rm -rf node_modules/; \
    rm -rf libraries/vendor/; \
    rm -f administrator/cache/autoload_psr4.php; \
    rm -rf installation/template/css"
    alias jinstall="jclean; composer install; npm ci"
```

Tím se v systému odstraní všechny zkompilované soubory a spustí se čistá
instalace jako jeden příkaz zavoláním `jinstall` uvnitř instalace Joomla.

## Poněkud delší úvodní průvodce

Joomla je v dnešní době podobná mnoha jiným webovým nástrojům. Obsahuje rozsáhlou část v PHP
a stále více kódu JavaScriptu. Zatímco programování v PHP nevyžaduje tolik
přípravy, JavaScript vyžaduje mnoho podpůrných nástrojů. Hlavním důvodem
je, že nikdo nepíše kód způsobem, kterému rozumí každý prohlížeč,
takže kód je třeba transp érováním převést například z ES6 na kompatibilní
verzi JavaScriptu. Totéž platí pro CSS. V Joomla používáme
SASS, které se převede na nativní CSS, aby mu rozuměl každý prohlížeč.
Nevýhodou je, že nastavení vývojového prostředí je poněkud složitější,
ale nástroje usnadňují programování. Díky sledování změn a automatickému
obnovování prohlížeče můžete své změny vidět v reálném čase.

### PHP

Mělo by stačit spustit `composer install`, protože tím se nainstalují závislosti PHP
uložené v souboru *composer.lock*. Můžete to provést tolikrát, kolikrát
chcete. Nové balíčky se nainstalují pouze tehdy, když se soubor
*composer.lock* změní. Nespouštějte `composer update`, protože tím
aktualizujete všechny balíčky na novější verze a aktualizujete
soubor *composer.lock*.

**Poznámka:** Možná budete muset spustit `composer install` s volbou
`--ignore-platform-reqs`, abyste ignorovali požadavky na platformu
specifikované v Composeru. To znamená, pokud nemáte nainstalované rozšíření
LDAP pro PHP.

### Skripty Node/npm

Node.js obsahuje správce balíčků s názvem NPM (v některých ohledech stejný
jako Composer). NPM má příkaz `run` a připravili jsme některé skripty,
které vám usnadní práci. Příkazy musíte spouštět v kořenovém adresáři
úložiště, pokud jste změnili soubory JS nebo SASS. Dříve bylo nutné jednou
spustit `npm ci` pro instalaci závislostí.

#### npm run build:css (do Joomla 6.1)

Zkompiluje soubory SASS do CSS a také vytvoří minifikované soubory.

#### npm run build:js (do Joomla 6.1)

Zkompiluje a transp éruje soubory JavaScriptu do správného formátu
a vytvoří minifikované soubory.

#### Od Joomla 6.2 používejte následující příkazy:

- npm run build -- -n <extension> pro opětovné sestavení konkrétního rozšíření 
- spusťte npm run builders-list, abyste zjistili název rozšíření
- npm run build -- --all pro opětovné sestavení všeho

## Možné problémy

Při spuštění příkazu composer install se můžete setkat s těmito chybami

```
    Problem 1
        - Installation request for joomla/ldap 2.0.0-beta -> satisfiable by joomla/ldap[2.0.0-beta].
        - joomla/ldap 2.0.0-beta requires ext-ldap * -> the requested PHP extension ldap is missing from your system.
    Problem 2
        - Installation request for symfony/ldap v5.1.5 -> satisfiable by symfony/ldap[v5.1.5].
        - symfony/ldap v5.1.5 requires ext-ldap * -> the requested PHP extension ldap is missing from your system.
```

Řešením je spustit composer install s volbou
`--ignore-platform-reqs`, která ignoruje požadavky na platformu
specifikované v Composeru. To znamená, pokud nemáte nainstalované
rozšíření LDAP pro PHP.

```
    composer install --ignore-platform-reqs
```

Pokud se zobrazí chyba přihlášení, jak je uvedeno níže, odstraňte
soubor `administrator/cache/autoload_psr4.php`.

![obrazovka chyby přihlášení do Joomly 4](../../../en/images/hosting-local/local-environment-setup/01-joomla-4-login-error-screen.png)

*Přeložil openai.com*