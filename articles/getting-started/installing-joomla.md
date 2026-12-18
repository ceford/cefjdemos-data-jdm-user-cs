<!--
{
    "source": "https://docs.joomla.org/J4.x:Installing_Joomla",
    "title": "Instalace Joomla",
    "description": " ",
    "author": ""
}
-->

## Úvod

Instalace Joomla! poprvé je velmi snadná. Po dokončení
předběžných kroků, nastavení hostingového prostředí a vytvoření
databáze nastaví vestavěný webový instalátor Joomla váš nový web
během několika minut. Předchozí kroky:

### Nastavení hostingu

Pokud jste ještě nenastavili hostingové prostředí, musíte to udělat nyní,
ať už na hostingové službě, nebo na místním počítači.

Kromě toho musí být některá nastavení PHP dostatečná pro instalaci Joomla.
Nastavení se obvykle nacházejí v konfiguračním souboru *php.ini* nebo
*user.ini* na serveru. Pokud používáte sdílený hosting, obraťte se na
poskytovatele hostingu a zjistěte, jak tato nastavení změnit, pokud je to
možné. Pokud pracujete na localhostu, například s
XAMPP, nebo na
VPS či dedikovaném hostiteli, tato nastavení by vás neměla omezovat
a můžete je nastavit sami.

Minimální hodnoty souboru *php.ini* jsou uvedeny níže:

- *memory_limit:* 256M
- *upload_max_filesize:* 64M
- *post_max_size:* 64M
- *max_execution_time:* 30

Je možné pracovat s nižšími hodnotami upload_max_filesize a
post_max_size, ale větší rozšíření se nepodaří nahrát a mohou způsobit
nepředvídatelné problémy.

### Nastavení databáze

Pokud jste ještě nenastavili databázi, udělejte to nyní. Postup pro hostingovou
službu cPanel je popsán v návodu [Hosting cPanel](jdocmanual?article=user/hosting/cpanel-hosting). Existuje také návod *Vytvoření databáze pro Joomla!*,
který popisuje metody pro localhost a phpMyAdmin.

Budete si muset poznamenat základní informace o databázi potřebné při
spuštění samotné instalace Joomla.

- Umístění databáze, obvykle *localhost* i na hostingové službě.
  Může jít o server konkrétního hostitele, například *`dbserver1.yourhost.com`*.
- Název databáze
- Uživatelské jméno databáze
- Heslo uživatele databáze

## Příprava instalace

### Stažení a nahrání souborů balíčku Joomla!

Stáhněte aktuální vydání Joomla! z odkazu na stránce
[Download Joomla](https://downloads.joomla.org/)

Přesuňte stažený soubor zip s instalačním balíčkem Joomla na server.
U hostingové služby můžete použít funkci Upload ve Správci souborů
cPanelu nebo můžete stažený soubor zip Joomla 5.x přenést na server
pomocí FTP klienta. K dispozici je několik FTP klientů.
Zde je podrobné [Porovnání softwaru FTP klientů](https://en.wikipedia.org/wiki/Comparison_of_FTP_client_software).
Pokud si nejste jisti, použijte FileZilla.

Je lepší přesunout stažený balíček zip na server a
rozbalit jej tam, než jej rozbalovat lokálně a následně přesouvat strom
souborů. Webové soubory se obvykle nahrávají do kořenové složky
hostingové služby. Ta se obvykle jmenuje `public_html`, ale další varianty
zahrnují `htdocs`; záleží na tom, jak váš hostitel nastavil
server. Pro účely Joomla můžete soubory nahrát přímo do
*public_html* nebo do podsložky, kterou jste v něm vytvořili.

**Upozornění:** Pokud soubory rozbalíte na vlastním počítači a poté je zkopírujete na
server, přesuňte pouze složky a soubory obsažené **uvnitř**
balíčku Joomla. Pokud složky a soubory rozbalíte do složky,
například pojmenované *`Joomla`*, a poté tuto složku nahrajete, bude váš web
přístupný na adrese *`yoursitename.com/Joomla`* místo
*`yoursitename.com`*. Podsložku můžete přejmenovat z Joomla na
něco vhodnějšího pro váš web, například jblog, což může být
praktické. **Poznámka:** názvy adresářů by měly být psány malými písmeny, bez
mezer a k oddělení slov by se měly používat pomlčky místo podtržítek.

Soubory balíčku zip lze rozbalit přímo na hostiteli pomocí
různých nástrojů příkazového řádku (např. unzip), které musí být
nainstalovány na serveru. Pokud vaše hostingová služba používá
administrační nástroj cPanel, můžete ve Správci souborů stisknout tlačítko
Extract. Kromě toho lze k tomuto účelu použít také
bezplatný nástroj třetí strany Akeeba Kickstart.
Rozbalené soubory a adresáře budou umístěny v aktuální složce. Rozbalení na místním
počítači závisí na vašem operačním systému. Zkuste kliknout pravým tlačítkem
a podívejte se, zda je k dispozici nabídka pro rozbalení. V takovém případě
může váš operační systém umístit soubory do složky se stejným názvem jako
soubor zip. Po rozbalení můžete soubor zip odstranit a přejmenovat
složku s rozbalenými soubory na něco krátkého a vhodného pro použití v adrese URL.

## Zahájení instalace

Po splnění výše uvedených požadavků, vytvoření databáze a umístění
požadovaných souborů Joomla jste připraveni nainstalovat Joomla. Spusťte
webový instalátor Joomla otevřením oblíbeného prohlížeče a přejděte na
doménové jméno webu. Při instalaci na hostingu použijete
*`https://www.yoursitename.com`*. Pokud instalujete Joomla lokálně,
použijete *`http://localhost/`* a měli byste uvidět instalační obrazovku.

![Instalátor Joomla, část 1, jazyk instalace a název webu](../../../en/images/getting-started/installing-joomla/01-site-name.png)

Joomla se pokusí automaticky určit pole *Výběr jazyka* podle jazyka vašeho
prohlížeče. V případě potřeby jej můžete změnit.

Vyplňte následující informace.

- **Název webu** Název vašeho webu — tento název lze později kdykoli změnit
  na stránce Globální konfigurace webu.

Po dokončení všech údajů na první stránce pokračujte výběrem tlačítka
*Nastavit přihlašovací údaje*.

## Přihlašovací údaje

Nyní by se měla zobrazit obrazovka s přihlašovacími údaji.

![Instalátor Joomla, část 2, přihlašovací údaje](../../../en/images/getting-started/installing-joomla/02-login-data.png)

Vyplňte následující informace.

- **Skutečné jméno** Jméno superuživatele. Tímto jménem vás Joomla
  pozdraví po přihlášení.
- **Uživatelské jméno účtu superuživatele** Uživatelské jméno pro
  *superuživatele*. Jako jméno administrátora nepoužívejte *admin*!
- **Heslo administrátora** Nezapomeňte, že superuživatel má maximální
  kontrolu nad rozhraním webu a administrace, proto použijte silné heslo.
  Později jej můžete změnit pomocí položky **Můj profil** v rozhraní
  *Administrace*.
- **E-mailová adresa superuživatele** E-mailová adresa superuživatele.
  Zadejte platnou e-mailovou adresu pro případ, že zapomenete své heslo.
  Na tuto e-mailovou adresu obdržíte odkaz pro změnu hesla superuživatele.

Po dokončení všech údajů na druhé stránce pokračujte výběrem tlačítka
*Nastavit připojení k databázi*.

## Konfigurace databáze

Zadejte informace o databázi, které jste si poznamenali při jejím vytváření
pro tuto instalaci.

![Instalátor Joomla, část 3, konfigurace databáze](../../../en/images/getting-started/installing-joomla/03-database.png)

Pro zjednodušení tyto pokyny popisují instalaci s databází MySQLi. Pokyny
na instalační stránce jsou srozumitelné samy o sobě, ale zde jsou uvedeny
znovu:

- **Typ databáze** MySQLi je běžně používaný typ databáze
- **Název hostitele** Umístění vaší databáze. Obvykle se používá *localhost*,
  a to i u hostingových služeb. Někteří poskytovatelé však používají
  konkrétní databázový server, například *dbserver1.yourhost.com*.
- **Uživatelské jméno** Uživatelské jméno používané pro připojení k databázi
- **Heslo** Heslo uživatele databáze (nikoli vaše heslo
  administrátora)
- **Název databáze** Název databáze
- **Prefix tabulek** Tento prefix se automaticky generuje jako bezpečnostní
  prvek. Můžete přijmout náhodně vygenerovaný výchozí prefix nebo jej změnit.
  Nezapomeňte však na konec prefixu přidat znak podtržítka (`_`).
- **Šifrování připojení** Určuje, jak má být připojení k databázi
  šifrováno. Pokud nevíte, ponechte výchozí nastavení. Tato možnost však
  umožňuje podnikům, které pro připojení k databázi používají jednosměrné
  nebo obousměrné ověřování, takové připojení nakonfigurovat.

Všechny tyto volby a další nastavení lze po dokončení instalace upravit na
stránce Globální konfigurace webu v části *Možnosti serveru*. Upozorňujeme,
že pokud tato nastavení po instalaci změníte, instalace přestane fungovat,
pokud nemáte úplnou kopii aktuálně používané databáze instalace Joomla.
Běžným důvodem ke změně je aktualizace uživatelského jména a hesla databáze
nebo přesun existující instalace na nový server s odlišnými parametry.

Po výběru tlačítka *Instalovat Joomla* by se měl zobrazit indikátor průběhu
instalace Joomla.

![Instalátor Joomla, část 4, indikátor průběhu instalace](../../../en/images/getting-started/installing-joomla/04-installer-progress.png)

Po dokončení instalace by se měla zobrazit stránka s informací o úspěšném
dokončení.

## Dokončení

### Úspěšné dokončení instalace

Gratulujeme! Váš web Joomla je připraven.

![Instalátor Joomla, část 5, váš web Joomla je připraven](../../../en/images/getting-started/installing-joomla/05-site-ready.png)

Výše uvedený snímek obrazovky zobrazuje vývojářskou instalaci. Produkční instalace
složku Installation automaticky odstraní.

Pokud chcete začít Joomla ihned používat bez instalace dalších jazyků,
můžete vybrat *Otevřít administraci* a přejít na *Nástěnku administrace*
nebo vybrat *Otevřít web* a přejít na domovskou stránku webu. Může se
zobrazit část s doporučeným nastavením PHP.

- **Doporučené nastavení** Tato nastavení jsou doporučena ve vaší konfiguraci
  PHP, ale nezabrání instalaci Joomla. Výše uvedené pokyny popisují, jak je
  lze v případě potřeby změnit.

### Další jazyky

V rámci procesu instalace Joomly máte možnost nainstalovat další jazyky
ještě před dokončením instalace.

Chcete-li tak učinit, vyberte tlačítko Instalovat další jazyky.

Tím se dostanete na další instalační stránku, kde můžete vybrat
požadované jazyky.

#### Instalace dalších jazyků

Zobrazí se seznam jazykových balíčků.

![Instalátor Joomly, část 6, instalace dalších jazyků](../../../en/images/getting-started/installing-joomla/06-additional-languages.png)

Vyberte až 3 jazyky, které chcete nainstalovat. (Instalace více než 3 jazyků
najednou může způsobit problémy s časovým limitem; další jazyky můžete
nainstalovat později.)

Pamatujte na následující:

- Jazykové balíčky zahrnuté ve vlastních distribucích nebudou v této fázi
  uvedeny, protože již jsou nainstalovány.
- Verze navržených balíčků bude odpovídat hlavní verzi Joomly
  (5.0.x, 5.1.x atd.). Vedlejší verze balíčku nemusí odpovídat, například
  instalujete verzi 5.0.3 a zobrazí se jazykový balíček 5.0.2.
- Jazykové balíčky, jejichž verze v uvedeném příkladu neodpovídají,
  mohou obsahovat nepřeložené řetězce.
- Neodpovídající jazykové balíčky budou nabídnuty jako aktualizace, jakmile
  registrované překladatelské týmy balíčky aktualizují. Dostupná aktualizace
  se zobrazí v Ovládacím panelu i v části **Rozšíření → Aktualizace**.
  Toto chování je podobné jako u **Rozšíření → Instalovat jazyky**.

Vyberte *Další* a během instalace jazykového balíčku nebo balíčků se zobrazí
ukazatel průběhu.

#### Výběr výchozího jazyka

Po dokončení instalace jazyků se zobrazí podobná obrazovka *Gratulujeme!
Vaše stránka Joomla je připravena.* Rozdílem bude seznam nainstalovaných jazyků,
který vám umožní vybrat výchozí jazyk pro rozhraní webu a administrátora.

![Instalátor Joomly, část 7, výběr výchozího jazyka](../../../en/images/getting-started/installing-joomla/07-choose-default-language.png)

- Vyberte výchozí jazyk, který chcete používat.
- Po výběru výchozího jazyka potvrďte volbu tlačítkem *Nastavit výchozí jazyk*.
- Zobrazí se systémová zpráva potvrzující, že Joomla nastavila výchozí jazyk
  ADMINISTRÁTORA a WEBU. Tuto zprávu můžete zavřít.

#### Dokončení

Nyní můžete přejít na *Nástěnku administrátora*. Přihlaste se výběrem
možnosti *Otevřít administraci* nebo přejděte přímo na domovskou stránku webu
výběrem možnosti *Otevřít web*.

*Přeložil openai.com*