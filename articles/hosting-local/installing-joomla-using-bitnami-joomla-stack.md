<!--
{
    "source": "https://docs.joomla.org/Installing_Joomla!_using_BitNami_Joomla!_stack",
    "title": "Instalace Bitnami",
    "description": " ",
    "author": ""
}
-->

## Předmluva

**POZNÁMKA:** BitNami Joomla! stack již neexistuje jako samostatný instalační program.
Místo toho je poskytován jako: 1) instance v cloudu, 2) kontejner, buď
Kubernetes, nebo Docker, nebo 3) virtuální počítač. Virtuální počítač poběží ve vašem
operačním systému v hypervizoru, jako je Virtual Box nebo VMware Player.
Stále obsahuje všechny potřebné závislosti stejně jako samostatný instalační program.

Možnost 1 níže již není relevantní. Také v možnosti 2 je BitNami Lamp Stack dále
poskytován v cloudu nebo jako virtuální počítač. V každém případě Bitnami usnadňuje
úplnou instalaci Joomla! s dobrým výkonem na místním počítači.

Nejnovější verzi balíčku Bitnami pro Joomla! pro
Windows, Linux a Mac si můžete stáhnout na adrese <a href="http://bitnami.org/stack/joomla"
rel="nofollow noreferrer noopener">http://bitnami.org/stack/joomla</a>.

**Vyžaduje revizi!**

BitNami Joomla! Stack je instalační program typu vše v jednom, který usnadňuje
instalaci Joomly do vašeho počítače. Je zdarma, snadno se používá a
je samostatný. To znamená, že obsahuje a automaticky konfiguruje
všechny části softwaru (závislosti) potřebné ke spuštění Joomly pro
vývojové nebo produkční účely, včetně Apache HTTP Serveru, MySQL
a PHP.

## Možnost 1: Joomla! stack (doporučeno)

Tato metoda předpokládá, že již máte nainstalované prostředí
(**W**indows/**L**inux/**M**ac)...**AMP**(Apache HTTP Server, MySQL a
PHP).

### Instalace Joomla! Stack

Bez ohledu na to, jaký operační systém používáte (Windows / Linux /
Mac), je proces instalace stejný.

Stáhněte si nejnovější verzi Joomla! Stack z
<a href="http://bitnami.org/stack/joomla"
rel="nofollow noreferrer noopener">webu BitNami</a>.

Vyhledejte instalační program, který jste právě stáhli (název souboru bude podobný
bitnami-joomla-VERSION-linux-installer.run. Dvojitým kliknutím na ikonu
spusťte instalační program.

Pokud používáte Linux, musíte souboru nejprve přidělit oprávnění ke spuštění
pomocí tohoto příkazu:

chmod +x /path/to/bitnami-joomla-VERSION-linux-installer.run

<img src="https://docs.joomla.org/images/a/a0/Joomla_welcome2.png"
decoding="async" data-file-width="614" data-file-height="538"
width="614" height="538" alt="Nastavení Joomla Bitnami lampstack" />

Klikněte na „Next“.

<img src="https://docs.joomla.org/images/5/5f/Joomla_components2.png"
decoding="async" data-file-width="614" data-file-height="538"
width="614" height="538" alt="Komponenty Joomla Bitnami lampstack" />

Vyberte komponenty, které chcete nainstalovat. Pokud si nejste jisti, ponechte
zaškrtnuté výchozí komponenty. Po dokončení klikněte na „Next“.

<img src="https://docs.joomla.org/images/0/0a/Joomla_directory2.png"
decoding="async" data-file-width="614" data-file-height="538"
width="614" height="538" alt="Instalační adresář Joomla Bitnami lampstack" />

Nyní budete dotázáni, kam chcete program nainstalovat. Zadejte
umístění, kam chcete nainstalovat BitNami Joomla! stack, a po dokončení klikněte
na „Next“.

<img src="https://docs.joomla.org/images/3/3c/Joomla_userdata2.png"
decoding="async" data-file-width="614" data-file-height="538"
width="614" height="538" alt="Uživatelský účet Joomla Bitnami lampstack sdmin" />

Uživatelské jméno a heslo, které zde zadáte, budou použity k vytvoření účtu
správce v Joomla! Po dokončení klikněte na „Next“.

<img src="https://docs.joomla.org/images/8/8b/Joomla_sitename2.png"
decoding="async" data-file-width="614" data-file-height="538"
width="614" height="538" alt="Název webu Joomla Bitnami lampstack" />

Zadejte název, který chcete použít pro svůj web Joomla, a klikněte na „Next“.

<img src="https://docs.joomla.org/images/d/dd/JoomlaReadytoinstall2.png"
decoding="async" data-file-width="614" data-file-height="538"
width="614" height="538" alt="Joomla Bitnami lampstack Připraveno k instalaci 2" />

Instalační program umožňuje nakonfigurovat e-mailový účet, aby Joomla! mohla
odesílat oznámení e-mailem. Klikněte na „Next“.

<img src="https://docs.joomla.org/images/9/9d/JoomlaCopyingfiles2.png"
decoding="async" data-file-width="614" data-file-height="538"
width="614" height="538" alt="Joomla Bitnami lampstack Kopírování souborů" />

Chvíli počkejte, než instalační program zkopíruje soubory a nakonfiguruje vaši
instalaci Joomla!.

<img src="https://docs.joomla.org/images/e/ea/Joomlafinalscreen2.png"
decoding="async" data-file-width="614" data-file-height="538"
width="614" height="538" alt="Závěrečná obrazovka Joomla Bitnami lampstack" />

Joomla! je nyní nastavena a připravena k použití. Kliknutím na „Finish“ spusťte
aplikaci.

<img src="https://docs.joomla.org/images/8/8d/JoomlaManager.png"
decoding="async" data-file-width="784" data-file-height="586"
width="784" height="586" alt="Správa serverů Joomla Bitnami lampstack" />

Pomocí nástroje pro správu lze snadno spouštět a zastavovat servery Apache
a MySQL.

<img
src="https://docs.joomla.org/images/7/73/Joomlaapplicationscreen2.png"
decoding="async" data-file-width="982" data-file-height="729"
width="982" height="729" alt="Obrazovka aplikace Joomla" />

Databázi Joomla! můžete snadno spravovat pomocí phpMyAdmin.

<img src="https://docs.joomla.org/images/f/f3/JoomlaphpMyAdmin.png"
decoding="async" data-file-width="982" data-file-height="751"
width="982" height="751" alt="Obrazovka phpMyAdmin" />

## Možnost 2: BitNami LAMPStack a Joomla!

### Co je BitNami LAMPStack?

BitNami LAMPStack je bezplatný, snadno instalovatelný balíček, který obsahuje všechny
části softwaru (závislosti) potřebné k nastavení a spuštění prostředí LAMP (Apache, MySQL
a PHP pro Linux) pro účely vývoje nebo produkčního nasazení. Je soběstačný, neprovádí
žádné změny ve vašem systému a lze jej snadno odinstalovat. Nejnovější verzi BitNami LAMPStack pro Linux si můžete stáhnout na adrese
<a href="http://bitnami.org/stack/lampstack"
rel="nofollow noreferrer noopener">http://bitnami.org/stack/lampstack</a>.
K dispozici je také <a href="http://bitnami.org/stack/wampstack"
rel="nofollow noreferrer noopener">verze pro Windows</a>
a <a href="http://bitnami.org/stack/mampstack"
rel="nofollow noreferrer noopener">verze pro OS X</a>.

Bez ohledu na to, jaký operační systém používáte (Windows / Linux /
Mac), je proces instalace stejný.

### Instalace BitNami LAMPStack

Vyhledejte instalační program, který jste právě stáhli z webu BitNami
(název souboru bude podobný jako
bitnami-lampstack-VERSION-linux-installer.run). Dvojitým kliknutím na ikonu
spusťte instalační program.

<img src="https://docs.joomla.org/images/1/14/Lampstack_welcome.png"
decoding="async" data-file-width="516" data-file-height="391"
width="516" height="391" alt="Úvodní obrazovka BitNami lampstack" />

Klikněte na „Forward“.

<img src="https://docs.joomla.org/images/7/78/Lampstack_directory.png"
decoding="async" data-file-width="516" data-file-height="391"
width="516" height="391" alt="Adresář BitNami lampstack" />

Nyní budete vyzváni k výběru umístění, kam chcete program nainstalovat.
Vyberte umístění ve svém počítači a po dokončení klikněte na „Forward“.

<img src="https://docs.joomla.org/images/2/22/Lampstack_passwd.png"
decoding="async" data-file-width="516" data-file-height="391"
width="516" height="391" alt="Heslo BitNami lampstack" />

Zadejte heslo uživatele root MySQL. Toto bude heslo uživatele „root“
pro databázi.

<img
src="https://docs.joomla.org/images/7/72/LampstackReadytoinstall.png"
decoding="async" data-file-width="516" data-file-height="391"
width="516" height="391" alt="BitNami lampstack Připraveno k instalaci" />

Instalační program je nyní připraven zahájit instalaci. Klikněte na
„Forward“.

<img src="https://docs.joomla.org/images/1/19/LampstackCopyingfiles.png"
decoding="async" data-file-width="516" data-file-height="391"
width="516" height="391" alt="BitNami lampstack Kopírování souborů" />

Počkejte chvíli, než instalační program zkopíruje soubory a nakonfiguruje
instalaci LAMPStack.

<img src="https://docs.joomla.org/images/b/bc/Lampstackfinalscreen.png"
decoding="async" data-file-width="516" data-file-height="391"
width="516" height="391" alt="BitNami lampstack závěrečná obrazovka" />

BitNami LAMPStack je nyní nastaven a připraven k použití. Kliknutím na
„Finish“ spusťte aplikaci.

### Ruční instalace Joomla!

Postupujte podle pokynů uvedených v článku Instalace
Joomla.

*Přeložil openai.com*