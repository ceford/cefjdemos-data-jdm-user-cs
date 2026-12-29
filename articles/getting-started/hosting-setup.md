<!--
{
    "source": "https://docs.joomla.org/J4.x:Hosting_Setup",
    "title": "Nastaven\u00ed hostingu",
    "description": " ",
    "author": ""
}
-->

## Úvod

Tato stránka poskytuje základní informace všem, kdo se s technologií
hostingu setkávají úplně poprvé. Webové stránky si můžete nastavit na
vlastním notebooku nebo stolním počítači. Tomuto způsobu se říká lokální
hosting a je vhodný k experimentování s novými funkcemi a je zcela zdarma.
Aby byl obsah vašich webových stránek dostupný i zbytku světa, budete
potřebovat účet u hostingové služby, za který budete muset platit.

## Podpůrný software

Joomla! je aplikace, která závisí na třech položkách podpůrného softwaru:
skriptovacím jazyku PHP, databázi (jedna z možností MySQL, MariaDB nebo
PostgreSQL) a webovém serveru (jeden z možností Apache, Nginx, Microsoft IIS
nebo ...). V následujících
tabulkách jsou uvedena čísla verzí:

- **Doporučeno**: verze, kterou je vhodné používat, nebo novější.
- **Podporováno**: nejnižší verze, pro kterou se v Joomla! opravují chyby.
- **Minimum**: nejnižší verze, se kterou Joomla! funguje. Pokud používáte verzi
  nižší než **Podporováno**, musíte případné problémy vyřešit sami.

### Požadavky pro Joomla! 6.x

| Software           | Doporučeno | Podporováno | Minimum   |
|--------------------|------------|-------------|-----------|
| PHP                | 8.4        | 8.3.0       | 8.3.0     |
| **Databáze**       |            |             |           |
| MySQL              | 8.4        | 8.0.13      | 8.0.13    |
| MariaDB            | 12.0       | 10.6        | 10.4      |
| PostgreSQL         | 17.6       | 14.0        | 12.0      |
| **Webové servery** |            |             |           |
| Apache             | 2.4        | 2.4         | Neuvedeno |
| Nginx              | 1.29       | 1.26        | Neuvedeno |
| Microsoft IIS      | 10         | 10          | Neuvedeno |

### Požadavky pro Joomla! 5.x

| Software           | Doporučeno | Podporováno | Minimum |
|--------------------|------------|-------------|---------|
| PHP                | 8.3        | 8.1.0       | 8.1.0   |
| **Databáze**       |            |             |         |
| MySQL              | 8.1        | 8.0.13      | 8.0.13  |
| MariaDB            | 11.1.0     | 10.4.0      | 10.4.0  |
| PostgreSQL         | 16.0       | 12.0        | 12.0    |
| **Webové servery** |            |             |         |
| Apache             | 2.4        | 2.4         | 2.4     |
| Nginx              | 1.25       | 1.21        | 1.21    |
| Microsoft IIS      | 10         | 10          | 10      |

## Hostingové služby

Komerční hostingové služby poskytují vše, co potřebujete k provozu
webových stránek. Některé poskytují také instalaci oblíbených aplikací
jedním kliknutím, například systémů pro správu obsahu, diskusních fór,
wiki a podobně. Upozorňujeme však, že odborníci na fóru Joomla nedoporučují
používat instalaci Joomly jedním kliknutím.

Každá hostingová služba nabízí různé tarify v různých cenových úrovních.
Čím více platíte, tím více místa na disku a přenosové kapacity získáte,
spolu s větším počtem e-mailových adres, databází a podobně. Některé
poskytují také doménové jméno zdarma. Většinou však musíte za doménové
jméno zaplatit a hradit malý roční registrační poplatek.

## Hosting zdarma

Nic jako hosting zdarma neexistuje! Hostingová služba partnera Joomla však
nabízí webové stránky Joomla zdarma v doméně joomla.com. Díky tomu si můžete
zcela zdarma vyzkoušet vlastní plně funkční webové stránky Joomla. Je to
podobné tarifu sdíleného hostingu, ale s omezeními a častými výzvami
k přechodu na placený tarif. Bezplatný tarif je navíc nutné obnovovat
každých 30 dní, jinak bude ukončen. Následující článek popisuje kroky
potřebné k nastavení bezplatných webových stránek Joomla.

* [Bezplatný hosting Joomla](jdocmanual?article=user/hosting/free-hosting)

Pokud zjistíte, že se vám Joomla líbí, můžete přejít na placený tarif nebo
se poohlédnout jinde po hostingové službě, která odpovídá vašim potřebám
a rozpočtu.

## Sdílený hosting

Můžete získat minimální hostingový plán za přibližně £/$/e50 ročně. Tato
úroveň plánu se často označuje jako sdílený hosting a je vhodná pro
vše, co nezahrnuje citlivá data. Firmy by měly vyhledat odborné
poradenství ohledně vhodných hostingových plánů. Výběr hostingové služby
není bez problémů. Nejlevnější služby mohou mít nepřiměřeně omezující nastavení
*php.ini*, které není uvedeno v jejich reklamních materiálech. Některé mohou mít
špatnou pověst, pokud jde o podporu.

Pokud zvolíte sdílený hostingový plán, zkontrolujte následující:

- Podporu PHP aplikací, jako jsou Joomla, WordPress a Mediawiki.
- Místo na disku: 500 MB je absolutní minimum. 1 GB nebo více by bylo lepší,
  pokud plánujete používat velké množství obrázků.
- Počet databází: Joomla používá jednu, ale brzy zjistíte, že potřebujete 5
  nebo 10 či více. Některé plány nabízejí neomezený počet v rámci celkového
  přiděleného místa na disku.
- Velikost databáze: při použití inteligentního vyhledávání může databáze velmi rychle růst.
  Pokud sdílený hosting omezuje velikost databáze,
  bude důležité zjistit, jaké toto omezení je. Může to vést k tomu, že web
  přestane fungovat.
- Počet e-mailových adres: co nejvíce!
- Počet připojení HTTP a DB k serveru, který některé služby sdíleného
  hostingu omezují
- Zálohy: jak se provádějí a zda existuje dokument s podmínkami služby (TOS),
  který uvádí, kdo je za zálohy odpovědný.

Zkontrolujte také nabízený ovládací panel a platformu. Soudě podle příspěvků
na fóru většina používá cPanel v systému Linux. Hostingová služba by měla poskytovat veškerý
základní software pro podporu webových stránek:

- Webový server Apache 2.4+ – *indexy adresářů* by měly být zakázány. Podporovány jsou také:
  - Nginx 1.18+ (méně uživatelů, a tedy menší podpora na fóru)
  - Microsoft IIS\[6\] (méně uživatelů, a tedy menší podpora na fóru)
- Databáze MySQLi 8.1+ nebo klon MariaDB s podporou InnoDB. Podporováno je také:
  - PostgreSQL 11.0+ (méně uživatelů, a tedy menší podpora na fóru).
- Doporučuje se PHP 8+.
- Nástroj pro správu databází phpMyAdmin.

Před zakoupením zkontrolujte následující minimální požadavky Joomly na PHP:

- *memory_limit* – minimum: 256M
- *upload_max_filesize* – minimum: 64M
- *post_max_size* – minimum: 64M
- *max_execution_time* – doporučeno: 30
- *allow_url_fopen* – true

Mnoho těchto parametrů může uživatel nastavit v cPanelu. Zeptejte se, zda
je to možné.

Pokud jste si zakoupili doménové jméno, vaše hostingová služba jej pro vás
nastaví. Měla by vám také poskytnout IP adresu, kterou můžete používat, dokud
se registrace domény nepropaguje na servery DNS (Domain Name Servers),
což obvykle trvá několik hodin.

Následující článek ukazuje, co můžete očekávat, pokud si zakoupíte hostingový plán,
který zahrnuje uživatelské rozhraní cPanel.

* [Hosting s cPanelem](jdocmanual?article=user/hosting/cpanel-hosting)

## VPS hosting

Hostingový plán virtuálního privátního serveru (VPS) poskytuje plný přístup k serveru,
který sdílí hardware. Chová se jako vyhrazený počítač. Server můžete zastavit
a spustit, restartovat jej a instalovat vlastní software přesně tak, jako byste
to dělali na stolním počítači. Můžete vytvářet účty pro jednotlivé uživatele,
stejně jako u sdíleného hostingu. Obvykle můžete povolit některé funkce, které
u účtů sdíleného hostingu nejsou běžně povoleny.

Vyhrazené a cloudové hostingové plány jsou v principu podobné, ale nabízejí buď
vyhrazené prostředky, nebo prostředky přizpůsobené vašim potřebám.

Tyto pokročilé plány zde nejsou popsány.

## Lokální hosting

Většina jednotlivců, kteří vyvíjejí webové stránky, si uchovává místní kopie na notebooku nebo
stolním počítači, aby mohli testovat aktualizace či nová rozšíření nebo zkoušet nové návrhy.
Nastavení místního vývojového webu vyžaduje určité technické znalosti, ale
je poměrně snadné řídit se jednoduchými pokyny.

Následující články popisují, jak nastavit lokální hosting na různých typech
stolních či přenosných počítačů:

* [Lokální hosting v systému Windows](jdocmanual?article=user/hosting/local-hosting-on-windows) pouze pro Windows
* [Lokální hosting s XAMPP](jdocmanual?article=user/hosting/local-hosting-with-xampp) pro Linux, Mac a Windows.
* [Lokální hosting v systému Linux](jdocmanual?article=user/hosting/local-hosting-on-linux)

*Přeložil openai.com*