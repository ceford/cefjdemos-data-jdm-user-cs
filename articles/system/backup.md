<!--
{
    "source": "https://docs.joomla.org/jdocmanual?manual=user&heading=system&filename=backup.md",
    "title": "Z\u00e1lohov\u00e1n\u00ed",
    "description": " ",
    "author": ""
}
-->

## Nehody se stávají!

Do vytvoření a údržby webových stránek se vkládá mnoho času, úsilí a peněz.
Byla by škoda o všechno přijít kvůli nešťastné náhodě. Zálohování je u
běžných webů snadné. Velké nebo specializované weby pravděpodobně potřebují
radu odborníka.

## Strategie zálohování

Webové stránky Joomla! se skládají ze dvou částí:

* **Souborů** umístěných ve stromu kořenového adresáře Joomly. Mezi aktualizacemi
se soubory nemusí příliš měnit, protože většinou souvisejí s kódem. Mohou být
přidány nové obrázky a dokumenty a také úpravy šablon.
* **Databáze** umístěné někde jinde na hostitelském serveru. Databáze
obsahuje většinu obsahu webu a může se často měnit, protože uživatelé přidávají
nebo upravují obsah.

Každý vlastník webu potřebuje strategii pro obnovení webu v případě havárie.
Běžnou radou na fórech je **obnovit poslední zálohu**. Rozhodněte tedy,
co zálohovat a jak často.

Hostingové služby často pořizují **snímky** zákaznických webů a mohou být schopny
obnovit web do stavu ze včerejška, minulého týdne nebo minulého měsíce. To ale
může zahrnovat vše v účtu, například poštu a další softwarové balíčky.
Nespoléhejte se na to při obnově webu Joomla.

Tento článek popisuje některé běžné **bezplatné** metody zálohování webů Joomla.
Můžete se rozhodnout za nástroje a/nebo služby pro zálohování platit, ale tím
se zde nezabýváme.

## Akeeba Backup

Pokud k navigaci použijete nabídku administrátora **Systém / Instalovat rozšíření
/ Instalovat z webu**, první položkou v seznamu je *Akeeba Backup*. Je v seznamu
první, protože má největší počet kladných hodnocení. Netřeba dodávat, že má
velmi dlouhou historii a bezvadnou pověst. Existuje bezplatná verze a placená
verze s některými dodatečnými funkcemi. To je běžný obchodní model vývojářů
rozšíření. Nemějte obavy! Bezplatná verze se snadno používá, neruší a pro
většinu webů je dostačující. Co umí:

* Akeeba Backup analyzuje vaši instalaci a určí optimální nastavení pro
vytvoření záložního souboru.
* Vytvoří složený záložní soubor obsahující všechny soubory webu a obsah
databáze.
* Ukládá zálohy s časovým razítkem, které lze podle potřeby spravovat,
stahovat nebo mazat.
* Stažený soubor má příponu .jpa. Pro stažení doporučuje použití FTP.
* K rozbalení souboru .jpa slouží samostatná aplikace Akeeba Kickstart.
To vše je popsáno na stránce Akeeba Manage Backups.
* Po rozbalení se web nainstaluje pomocí instalačního programu Akeeba v pořadí
podobném instalaci Joomly.
* Instalační program změní konfiguraci pro obnovení do jiného umístění
a vyzve k zadání údajů nové databáze.

Jediným pravděpodobným problémem je, že záložní soubor může být velmi velký
a pokud necháte zálohy hromadit, můžete překročit kvótu místa pro soubory.

Vyzkoušejte to! Nic to nestojí a zabere to několik minut místo hodin.

## Nástroje hostingu

Většina hostingových služeb poskytuje nástroje pro zálohování. Příklad:

### cPanel

Na stránce **Nástroje** obsahuje položka *Soubory* odkaz *Záloha*. Stránka
**Záloha** má tři možnosti:

*  **Úplná záloha:** Úplná záloha vytvoří archiv všech souborů a konfigurace
vašeho webu. Tento soubor můžete použít k přesunu účtu na jiný server nebo
k uchování místní kopie svých souborů.
* **Částečná záloha**
    - Stáhnout zálohu domovského adresáře
    - Stáhnout zálohu databáze (se seznamem databází)

K dispozici jsou také možnosti **Obnovit** každý z těchto typů záloh. Mohou být
dostupné také možnosti vytváření automatických záloh.

Jednotlivé složky lze pomocí Správce souborů cPanelu komprimovat v různých
formátech vhodných ke stažení. Databázi lze exportovat pomocí phpMyAdmin.
Žádná z těchto metod zde není popsána.

## Lokální nástroje

Někdy můžete potřebovat zálohovat web lokálně na notebooku nebo stolním počítači
v kanceláři. Například můžete chtít kopírovat web do hostingové služby nebo z ní
na místní počítač či z něj. Pokud máte místní instalaci Joomly, můžete použít
Akeeba Backup, jak je popsáno výše. Jinak můžete databázi a soubory Joomly
zálohovat odděleně.

### mysqldump

Pokud používáte MySQL, pravděpodobně máte k dispozici nástroj příkazového řádku
*mysqldump*. Zkuste tento příkaz:

```bash
/usr/local/mysql/bin/mysqldump -u root -p dbname > ~/tmp/dbname-dump.sql
```

kde `root` je uživatel, který má přístup k databázi, a `dbname` je název
databáze, kterou chcete exportovat. Můžete být vyzváni k zadání hesla.

Výstup můžete také přesměrovat do příkazu zip nebo gzip:
```bash
/usr/local/mysql/bin/mysqldump -u root -p dbname | gzip > ~/tmp/dbname-dump.sql.gz
```

### phpMySQL

Chcete-li provést stejnou úlohu pomocí místní instalace phpMyAdmin, otevřete ji a
vyberte databázi, kterou chcete exportovat. V horní části obrazovky vyberte
tlačítko **Export**. Ve výchozím nastavení používá rychlý export *Quick* jako
výstupní formát SQL. Zkuste to výběrem tlačítka **Export**. Budete vyzváni k
zadání názvu výstupního souboru.

Pokud vyberete možnost *Custom*, můžete zvolit možnost komprese výstupu, a to
žádnou, zip nebo gzip. Zkuste komprimovaný export a vyberte tlačítko
**Export**.

Exportovanou databázi je třeba **zkontrolovat**. Vytvořte novou databázi,
například `animporttest`, aby byla v seznamu databází poblíž jeho začátku. Po
výběru nové prázdné databáze použijte tlačítko **Import** v horní části
obrazovky. Ve formuláři pro import pomocí tlačítka **Browse** vyhledejte
exportovaný soubor a poté vyberte tlačítko **Import**.

**Kontrola** se vyplatila. Export gzip exportoval pouze tři tabulky. Export zip
fungoval bez problémů. Bylo to patrné z velikosti exportovaných souborů. Soubor
zip měl 4 MB, zatímco gzip měl pouze 75 kB. Někde musí být chyba!

### Zip a Gzip

Tyto nástroje příkazového řádku jsou poměrně rozšířené a často se používají
z grafických rozhraní. Například ve Finderu na Macu mohu vybrat adresář
obsahující web Joomla, kliknout pravým tlačítkem a vybrat možnost
**Compress**. Vytvoření archivu zip trvá několik sekund a původní soubory
neovlivní.

## Obnovení zálohy

Běžné doporučení z fór Joomla:

* Neobnovujte zálohu přes nefunkční web.
* Vyprázdněte databázi odstraněním všech tabulek, nebo vytvořte novou databázi
  a přiřaďte jí uživatele databáze.
* Odstraňte všechny adresáře a soubory v kořenovém adresáři Joomla.

## Akeeba Quickstart

Pokud jste použili Akeeba Backup, použijte k obnovení zálohy Akeeba Quickstart.
* Projděte si [videonávod](http://akee.ba/abrestoreanywhere).
* Stáhněte si Akeeba Quickstart (PDF, 94 kB)
  zdarma.
* Zkontrolujte, zda obnovený web funguje správně!

Akeeba Quickstart obnoví databázi i soubory Joomla. Jiné metody obnovují
databázi a soubory Joomla odděleně.

## Obnovení databáze

Pokud máte zálohu databáze, je nejlepší k jejímu obnovení použít systémové
nástroje. *phpMyAdmin* dokáže nainstalovat středně velké databáze, u velkých
databází mu však může dojít čas nebo paměť.

Pokud u své hostingové služby používáte cPanel, můžete databázi importovat ze
stránky *Backup / Restore*. To zde není popsáno.

Pokud máte přístup k příkazovému řádku, ať už u hostingové služby, nebo na
místním notebooku či stolním počítači, můžete k importu použít příkazový řádek
`mysql`. Nahrajte archiv databáze do dočasného umístění mimo svůj webový strom
a rozbalte jej tak, abyste měli soubor s příponou `.sql`. Poté použijte
následující příkaz:
```
mysql -u dbusername -p -D dbname < db_dump_file.sql
```

Nahraďte `dbusername`, `dbname` a `db_dumo_file.sql` skutečnými hodnotami pro
svůj web. Může být vyžadováno zadání uživatelského jména a hesla k databázi.
Může to chvíli trvat, ale proces by měl být dokončen.

## Obnovení souborů

Jde o jednoduché rozbalení komprimovaného souboru z poslední zálohy. Jenže
někdy to tak jednoduché není. V závislosti na operačním systému a zvolené
metodě se archivované adresáře a soubory mohou objevit v aktuálním adresáři
nebo v novém adresáři, případně můžete být vyzváni k zadání cílového adresáře.
Dokud nebudete vědět, jak se váš systém chová, může být nejlepší umístit archiv
do prázdného adresáře, rozbalit jej tam a potom přesunout obsahující adresář
tam, kam patří.

Někteří uživatelé dávají přednost použití SFTP k nahrání souborů z lokálně
rozbalených archivů na hostingovou službu. Souborů jsou tisíce, takže je to
poměrně časově náročné.

V kořenovém adresáři webu se nachází soubor `configuration.php`. Obsahuje název
databáze a přístupové údaje. Ujistěte se, že jsou pro obnovený web správné.
Soubor má nastavená přístupová oprávnění 444. Ta je třeba změnit na 644, abyste
mohli uložit případné provedené úpravy.

Pokud vše proběhne správně, měl by obnovený web fungovat a být ve stavu, v
jakém byl při vytvoření zálohy.

## Kopírování webu

Existuje několik dobrých důvodů ke kopírování celého webu z jednoho serveru na
jiný. Odborníci na fórech například často doporučují, aby si uživatelé vytvořili
lokální verzi webu na notebooku nebo stolním počítači pro účely testování,
například při zkoušení nových rozšíření nebo návrhů. Někdy se jednotlivec
rozhodne přejít k nové hostingové službě z důvodu ceny nebo výkonu.

Ať už je důvod jakýkoli, postup je poměrně jednoduchý: vytvořte zálohu na
původním webu a obnovte ji na cílovém webu. Je třeba dát pozor na několik věcí:

* Ujistěte se, že cílový hostitel splňuje minimální technické požadavky Joomla.
  To obvykle znamená požadované verze serveru, PHP a databáze.
* Po instalaci můžete zjistit, že některé nezbytné moduly nebyly povoleny.
  Většina hostingových služeb tyto problémy na požádání vyřeší.

*Přeložil openai.com*