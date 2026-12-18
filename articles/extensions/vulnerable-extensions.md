<!--
{
    "source": "https://docs.joomla.org/jdocmanual?manual=user&heading=extensions&filename=vulnerable-extensions.md",
    "title": "Zraniteln\u00e1 roz\u0161\u00ed\u0159en\u00ed",
    "description": " ",
    "author": ""
}
-->

## Zdroje rozšíření

Kdokoli může napsat a distribuovat rozšíření pro Joomla! jako službu
globální komunitě. Taková **rozšíření třetích stran** lze najít na webových
stránkách profesionálních vývojářů rozšíření, osobních blozích, na GitHubu a
v podobných repozitářích a na webu Joomla Extensions Directory.

## Zranitelná rozšíření

Jen velmi málo zdrojů nabízí záměrně škodlivá rozšíření. Obvykle je
**zranitelné rozšíření** takové, u kterého se po prvním vydání zjistí, že
obsahuje (nebo přispívá k) bezpečnostní zranitelnosti.

Zranitelná rozšíření nemusí být nutně špatně naprogramovaná. S vývojem webu
se mění technické požadavky a běžně přijímané postupy programování.
Aktivně vyvíjené projekty vydávají nové verze svých rozšíření podle toho, jak
se mění požadavky, a rychle opravují nahlášené zranitelnosti.

Pokud máte obavy z některého ze svých rozšíření, měli byste se podívat na
seznam zranitelných rozšíření Joomla
(VEL), který obsahuje informace o více než 240 převážně starých rozšířeních.

## Kontrola JED

Pokud máte obavy z rozšíření, které není uvedeno ve VEL, můžete použít rozšíření
JED Checker
(Kontrola JED). Toto rozšíření slouží ke kontrole rozšíření odeslaných za
účelem jejich uvedení v seznamu Joomla Extensions Directory. Instaluje se
stejně jako jakékoli jiné rozšíření. Při použití přijme soubor ZIP s
rozšířením a zkontroluje jeho obsah z hlediska souladu se standardy JED. Je
mimořádně užitečné i pro rozšíření, která nejsou uvedena v seznamu JED. Zde je
ukázka obrazovky:

![výsledek kontroly JED](../../../en/images/extensions/vulnerable-extensions/01-extensions-jed-checker.png)

400 souborů PHP s chybějícím upozorněním o licenci GPL se nachází v knihovnách
třetích stran s jinou licencí. 30 souborů identifikovaných skriptem Joomla
Anti-Malware Scan Script se rovněž nachází v těchto knihovnách třetích stran.
Na souborech s chybějícím zabezpečením JEXEC je také třeba zapracovat!

## Odstranění zranitelného rozšíření

### Vytvoření seznamu souborů k odstranění

Pokud jej dokážete najít, přečtěte si soubor XML rozšíření a přesně zjistěte,
které adresáře, soubory a databázové tabulky byly do vašeho systému přidány.
Soubor XML se nachází v původním archivu ZIP použitém během instalace
rozšíření. Například archiv ZIP rozšíření s názvem
mod_vulnerable by obsahoval soubor XML s názvem mod_vulnerable.xml
a mohl by obsahovat seznam souborů, jako je například tento:

```
    mod_vulnerable.php
    mod_vulnerable/vulnerable_file.txt
    mod_vulnerable/another_vulnerable_file.txt
    mod_vulnerable/yet_another_vulnerable_file.txt
    mod_vulnerable/index.html
```

### Odinstalace pomocí instalačního programu Joomla

Pomocí instalačního programu v administrátorské části Joomla! odinstalujte
zranitelné rozšíření. Možná bude také nutné odinstalovat související moduly,
komponenty nebo pluginy.

### Ověření dokončení procesu odinstalace

Nevěřte rozšíření, že bezpečně odstraní všechny své soubory. Porovnejte
adresáře a soubory ve svém systému se seznamem v XML souboru rozšíření a
ujistěte se, že všechny související soubory byly skutečně odstraněny.

### Volitelné odstranění souvisejících databázových tabulek

Zkontrolujte databázi a odstraňte všechny tabulky vytvořené rozšířením. Pro
usnadnění procesu aktualizace na nové verze mnoho odinstalačních skriptů
související databázové tabulky neodstraňuje. Seznam tabulek najdete v XML
souboru každého rozšíření.

Pokud plánujete nainstalovat bezpečnější, kompatibilní verzi stejného
rozšíření a chcete znovu použít stávající data, obvykle můžete databázové
tabulky ponechat beze změny.

### Odstranění odkazů v nabídce

Pouhé odstranění odkazů v nabídce na rozšíření nebo zrušení zveřejnění modulu
**nestačí** k ochraně vašeho webu! Dokud soubory rozšíření existují na vašem
serveru, jste zranitelní. Všimněte si, že v následujících příkladech může
útočník obejít indexový soubor Joomla! a přímo cílit na libovolný soubor
libovolného rozšíření.

```
    www.your_site.org/components/com_bad_component/vulnerable_file.php
    www.your_site.org/modules/mod_bad_module/vulnerable_file.php
```

*Přeložil openai.com*