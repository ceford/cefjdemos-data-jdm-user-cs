<!--
{
    "source": "https://docs.joomla.org/https:",
    "title": "Joomla 5 na 6 krok za krokem",
    "description": " ",
    "author": ""
}
-->

<div class="alert alert-warning">
<p class="h3">Varování</p>

Tato příručka předpokládá, že začínáte s Joomla 5.4.x. Pokud používáte starší verzi, před upgradem na Joomla 6.x se ujistěte, že jste provedli migraci nebo aktualizaci na Joomla 5.4.x.
</div>

## Úvod

Dobrá zpráva pro přechod z Joomla 5.4.x na 6.x: jedná se o upgrade, nikoli migraci. Proč? Ze dvou hlavních důvodů:

- Rozšíření pro Joomla 5 (J5), která odstranila veškeré zastaralé části kódu, používají aktuální kód Joomla a nevyžadují povolení zásuvného modulu Behaviour - Backward Compatibility, budou fungovat v Joomla 6 (J6)
- Většina ostatních bude fungovat s povoleným novým zásuvným modulem Behaviour - Backward Compatibility 6

Tato dokumentace odráží jednodušší postup tím, že kombinuje plánování a postup krok za krokem v jednom dokumentu. Přesto budete potřebovat určité dovednosti. Pro určení, zda byste měli upgrade provést sami, či nikoli, si přečtěte [[Migration Step by Step Self Assessment|Sebehodnocení]].

<div class="alert alert-info">
<p class="h3">Dokumentace pro vývojáře přechodu z 5.4 na 6.0 určená vývojářům rozšíření třetích stran.</p>

- [Odstraněné a zpětně nekompatibilní funkce](https://manual.joomla.org/60/removed-backward-incompatibility)
- [Nové zastaralé funkce](https://manual.joomla.org/60/new-deprecations)
- [Dokumentace k migracím](https://manual.joomla.org/migrations)
- [Nové funkce](https://manual.joomla.org/60/new-features/)
</div>

## Plánování přechodu z 5.4.x na 6.x

### Požadavky hostingu a technické požadavky

1. Zjistěte, zda vaše hostingové prostředí splňuje požadavky. Pokud prostředí vašeho serveru nesplňuje minimální [technické požadavky](https://manual.joomla.org/docs/get-started/technical-requirements/), nebudete moci provést upgrade na Joomla 6. Možnost upgradu se v komponentě Aktualizace Joomla nezobrazí.
    - PHP 8.3
    - MySQL 8.0.13
    - MariaDB 10.6.x
    - PostgreSQL 14.0

Informace o systému v Joomla 5 můžete zobrazit kliknutím na Systém -> Systémové informace. Pokud váš server nesplňuje požadavky, obraťte se na poskytovatele hostingu.

![Panel systému s vyznačeným odkazem na systémové informace](../../../en/images/migration/joomla-5-to-6-steps/01-steps-5-to-6-system-dashboard.png)

Následuje příklad prostředí, které splňuje technické požadavky. Zobrazuje MySQL 8.0.43, PHP 8.3, Joomla 5.4.x a vypnutý zásuvný modul zpětné kompatibility.

![Systémové informace zobrazující verzi Joomla, verzi PHP, typ databáze, verzi databáze a vypnutý zásuvný modul zpětné kompatibility](../../../en/images/migration/joomla-5-to-6-steps/02-steps-5-to-6-system-information.png)

2. Zkontrolujte kompatibilitu všech svých rozšíření s Joomla 6. Pro tento upgrade existuje několik scénářů týkajících se rozšíření třetích stran.

    1. Rozšíření může být kompatibilní s J5 a J6 BEZ použití zásuvného modulu zpětné kompatibility.
    2. Rozšíření může být kompatibilní s J5 a J6 S použitím zásuvného modulu zpětné kompatibility.
    3. Rozšíření může v J6 zdánlivě fungovat, ale při pokusu o jeho použití nebude funkční.
    4. Rozšíření může znefunkčnit celý web.

Nemějte obavy! Není to tak hrozné, jak to zní! Nejprve si promluvme o zásuvných modulech zpětné kompatibility.

<div class="alert alert-warning">
<p class="h3">Varování</p>

Pro upgrade z Joomla 5.4.x na 6.x MUSÍ být zásuvný modul zpětné kompatibility pro Joomla 5 VYPNUTÝ.
</div>

### Pluginy zpětné kompatibility

Plugin [Behaviour - Backward Compatibility 6](https://manual.joomla.org/60/compat-plugin/) dodávaný s Joomla 5.4.x slouží ke zlepšení zpětné kompatibility mezi Joomla 5 a Joomla 6. Plugin pomáhá rozšířením třetích stran používat třídy, které již nejsou součástí Joomla 6. Je implementován jako typ pluginu „Behaviour“, aby bylo zaručeno, že se načte před načtením jakéhokoli jiného pluginu.

![Stránka pluginů zobrazující pluginy zpětné kompatibility](../../../en/images/migration/joomla-5-to-6-steps/03-steps-5-to-6-bc-plugins.png)

Výše uvedený obrázek zobrazuje dva pluginy zpětné kompatibility:

1. Behaviour - Backward Compatibility a
2. Behaviour - Backward Compatibility 6

Plugin Behaviour - Backward Compatibility (bez čísla v názvu pluginu) je dodáván s Joomla 4.4.x za účelem vytvoření vrstvy zpětné kompatibility pro rozšíření Joomla 5. **Před upgradem na J6 musí být tento plugin deaktivován.**

Plugin Behaviour - Backward Compatibility 6 je dodáván s Joomla 5.4.x za účelem vytvoření vrstvy zpětné kompatibility pro rozšíření Joomla 6.

Během upgradu na J6 nemohou být aktivní oba pluginy. 

Před upgradem z Joomla 5 na Joomla 6 musí být plugin Behaviour - Backward Compatibility (bez čísla v názvu pluginu) deaktivován. Před upgradem na J6 se musíte ujistit, že všechna vaše rozšíření třetích stran mohou na vašem webu fungovat bez aktivovaného pluginu Behaviour - Backward Compatibility.

Po ověření, že všechna vaše rozšíření třetích stran jsou v J5 kompatibilní a plně funkční bez aktivovaného pluginu Behaviour - Backward Compatibility, jej můžete deaktivovat. Přesto doporučujeme postupovat opatrně. Před deaktivací pluginu zpětné kompatibility doporučujeme provést jednu z následujících dvou věcí:

1. Proveďte to na vývojovém/testovacím webu. Pokud byste tak omylem vynechali rozšíření, kvůli kterému se vaše administrace stane nepřístupnou, nedošlo by k vyřazení produkčního webu.
2. Ujistěte se, že máte přístup k databázi. V případě potřeby tak budete moci plugin rychle znovu aktivovat prostřednictvím databáze. Více informací najdete níže.

Při provádění upgradu na J5.4.x bude plugin Behaviour - Backward Compatibility 6 automaticky aktivován. V nových instalacích J6 bude plugin zpětné kompatibility ve výchozím nastavení deaktivován.

Plugin Behaviour - Backward Compatibility 6, který podporuje rozšíření fungující v J5, zůstane v J6 k dispozici. V J7 již nebude plugin zajišťovat zpětnou kompatibilitu rozšíření J5. Vývojáři rozšíření tak získají další dva roky na to, aby svá rozšíření učinili kompatibilními s J6 bez pluginu zpětné kompatibility. Záměrem je, aby při každém vydání nové verze životního cyklu plugin zpětné kompatibility podporoval předchozí životní cyklus až do vydání následujícího životního cyklu.

Lze plugin Behaviour - Backward Compatibility 6 v J6 někdy deaktivovat? To je dobrá otázka. Po ověření, že všechna vaše rozšíření třetích stran jsou kompatibilní a plně funkční bez aktivovaného pluginu zpětné kompatibility, můžete plugin Behaviour - Backward Compatibility 6 deaktivovat. Přesto doporučujeme postupovat opatrně. Před deaktivací pluginu Behaviour - Backward Compatibility 6 doporučujeme provést jednu z následujících dvou věcí:

1. Proveďte to na vývojovém/testovacím webu. Pokud byste tak omylem vynechali rozšíření, kvůli kterému se vaše administrace stane nepřístupnou, nedošlo by k vyřazení produkčního webu.
2. Ujistěte se, že máte přístup k databázi. V případě potřeby tak budete moci plugin rychle znovu aktivovat. Více informací najdete níže.

### Kontrola před aktualizací nebo Správa rozšíření

Teoreticky by vám kontrola před aktualizací měla říct, zda jsou vaše rozšíření třetích stran kompatibilní s J6. Kontrola před aktualizací je však užitečná pouze tehdy, pokud všichni vývojáři rozšíření nastavili u svých rozšíření informace o kompatibilitě. V ideálním případě by část **Rozšíření** kontroly před aktualizací měla uvést, zda rozšíření:

* Lze aktualizovat bez aktivovaného pluginu zpětné kompatibility
* Lze aktualizovat s aktivovaným pluginem zpětné kompatibility
* Je před aktualizací z J5 na J6 vyžadována aktualizace rozšíření
* Je zcela nekompatibilní

Testování ukázalo rozdíly mezi rozšířeními, která jsou kompatibilní, a těmi, která kompatibilní nejsou. Nejde o problém komponenty kontroly před aktualizací. Vývojáři rozšíření totiž prostřednictvím svých rozšíření odesílají informace, které by měly kontrolu před aktualizací správně naplnit. Pokud jejich rozšíření nejsou naprogramována tak, aby kontrole před aktualizací poskytla správné informace, nemůže s tím kontrola před aktualizací ani projekt Joomla! prakticky nic dělat. Dobrým zdrojem informací mohou být webové stránky vývojáře rozšíření třetí strany, kde si ověříte, jak by se s konkrétním rozšířením mělo nakládat při aktualizaci z J5 na J6.

Obrázek dále v této části ukazuje příklad komponenty kontroly před aktualizací v Joomla 5.4.x, konkrétně část Rozšíření.

V horní části se zobrazí rozšíření, která vyžadují aktualizaci. Přejděte do nabídky Systém -> Aktualizace -> Rozšíření a aktualizujte svá rozšíření.
Prostřední část zobrazuje rozšíření, u kterých nejsou od vývojáře rozšíření dostupné informace o aktualizaci. Bez otestování těchto rozšíření nebo kontaktování vývojáře nebudete vědět, zda jsou kompatibilní.

Dolní část zobrazuje rozšíření, která nevyžadují aktualizaci. To znamená, že rozšíření sdělují systému Joomla, že jsou kompatibilní s Joomla 6. Není uvedeno, zda vyžadují plugin zpětné kompatibility.

Upozorňujeme, že tato rozšíření nejsou projektem Joomla preferována. Tato rozšíření jsou uvedena pouze jako příklad. Byla náhodně vybrána z JED pro účely testu.

![Část Rozšíření kontroly před aktualizací](../../../en/images/migration/joomla-5-to-6-steps/04-steps-5-to-6-pre-update-check.png)

Doporučujeme používat část **Rozšíření** komponenty kontroly před aktualizací pouze jako velmi obecný přehled, nikoli jako stoprocentní zdroj pravdivých informací. Jinými slovy, v závislosti na používaných rozšířeních nemusíte komponentě kontroly před aktualizací důvěřovat.

*Jaký je tedy referenční zdroj?* Systém -> Správa rozšíření

![Ovládací panel systému s vyznačenou položkou Správa rozšíření](../../../en/images/migration/joomla-5-to-6-steps/05-steps-5-to-6-system-dashboard-manage.png)

Na obrazovce Rozšíření: Správa uvidíte všechna rozšíření třetích stran, která na webu používáte. Na níže uvedeném snímku obrazovky vidíte hlavní obrazovku. Ve sloupci Autor můžete na několika řádcích vidět jméno oblíbeného vývojáře rozšíření. Na několika řádcích můžete také vidět autora Joomla Project.

![Hlavní stránka Správa rozšíření](../../../en/images/migration/joomla-5-to-6-steps/06-steps-5-to-6-extensions-manage.png)

Zkontrolujte svá rozšíření třetích stran. Dále budete muset zjistit, zda jsou kompatibilní s J6 (s pluginem zpětné kompatibility nebo bez něj). Pokud kompatibilní nejsou, aktualizace nebude úspěšná.

### Tři způsoby, jak zkontrolovat kompatibilitu rozšíření třetích stran s J6

1. Zkontrolujte web vývojáře.
2. Vytvořte zálohu/kopii svého webu J5, obnovte ji na subdoméně, zapněte ladění a podle níže uvedeného postupu proveďte upgrade na J6. Zkontrolujte, zda se něco nerozbije. Pokud ano, zakažte každé rozšíření, které vyvolá chybu, a poznamenejte si ho. Budete muset kontaktovat vývojáře, protože rozšíření není kompatibilní s J6.
3. Nainstalujte čistý balíček J6 na subdoménu, povolte zásuvný modul Chování – Zpětná kompatibilita, nainstalujte všechna používaná rozšíření a zkontrolujte, zda fungují.

POZNÁMKA: Adresář rozšíření Joomla! Extensions Directory JED zobrazí odznaky kompatibility s Joomla 6 u rozšíření, která jsou kompatibilní s použitím zásuvného modulu zpětné kompatibility i bez něj.

Můžete zkombinovat výše uvedené postupy. Začněte s čistou instalací a otestujte svá rozšíření. Jakmile zjistíte, která fungují a která ne, můžete s vývojáři zjistit, jak daleko jsou s vývojem pro J6. POTÉ, co všechna vaše rozšíření fungují na čistém webu, budete vědět, že můžete **otestovat** úplný upgrade z J5.4.x na 6.x.

Možná budete chtít zjistit, zda rozšíření funguje bez povoleného zásuvného modulu zpětné kompatibility. V takovém případě budete potřebovat přístup k databázi. Naplánujte si to. Ujistěte se, že máte přístup k databázi.

Po instalaci nové instalace J6 bude zásuvný modul zpětné kompatibility zakázán.  Instalujte jednotlivá rozšíření postupně, jedno po druhém. Pokud vám některé z nich znepřístupní web, povolte zásuvný modul zpětné kompatibility prostřednictvím databáze.

Zásuvný modul zpětné kompatibility lze najít v databázi v tabulce #__extensions. Nazývá se plg_behaviour_compat6. Nastavením pole Enabled na hodnotu 0 zásuvný modul zakážete. Hodnotou 1 jej povolíte. Opětovným povolením zásuvného modulu zpětné kompatibility můžete znovu získat přístup do administrace Joomly (pokud rozšíření se zásuvným modulem zpětné kompatibility funguje).

NEBO

Jednotlivá rozšíření můžete zakázat v databázi, abyste mohli pokračovat v testování ostatních rozšíření a zjistit, zda budou fungovat bez povoleného zásuvného modulu kompatibility. Tyto záznamy se nacházejí v tabulce #__extensions. Chcete-li rozšíření zakázat, změňte pole Enabled na hodnotu 0.

V některých případech, když v J6 nainstalujete rozšíření, které není kompatibilní ani s povoleným zásuvným modulem zpětné kompatibility, ani bez něj, budete muset v databázi najít záznamy tohoto rozšíření (může jich být několik nebo mnoho) a zakázat je, dokud znovu nezískáte přístup do administrace. Tyto záznamy se nacházejí v tabulce #__extensions. Chcete-li rozšíření zakázat, změňte pole Enabled na hodnotu 0. Jakmile znovu získáte přístup do administrace Joomly, můžete jej správně odinstalovat přes Systém -> Spravovat -> Rozšíření. Poté kontaktujte vývojáře.

### Cassiopeia a Weblinks

#### Cassiopeia

Cassiopeia zůstane šablonou frontendu pro Joomla 6. Vaše úpravy by měly zůstat v pořádku, přesto doporučujeme otestovat je na vývojovém webu, abyste se ujistili.

#### com_weblinks

Rozšíření Weblinks funguje v J6 bez povoleného zásuvného modulu zpětné kompatibility ve verzi 5.4.0+:

- [Weblinks Evolved v JCM](https://magazine.joomla.org/all-issues/september-2025/joomla-weblinks-evolved-insights-from-gsoc-2025). 
- [Weblinks na JED](https://extensions.joomla.org/extension/weblinks/).

### Zkušební běh

V rámci plánování se doporučuje otestovat upgrade na subdoméně nebo lokálně a ověřit, že funguje bezchybně. Nezapomeňte si zaznamenat všechny kroky, které budete muset provést, aby upgrade proběhl **bezchybně**.

Jakmile upgrade otestujete na subdoméně nebo v místním prostředí a funguje **bezchybně**, můžete vytvořit zálohu produkčního webu a provést upgrade na něm. Pokyny krok za krokem najdete níže.

## Upgrade krok za krokem

Web, který budete upgradovat, musí splňovat všechny technické požadavky a musí na něm běžet Joomla 5.4.x, aby bylo možné upgrade provést. Pokud na vašem webu zatím neběží Joomla 5.4.x, aktualizujte ji na verzi 5.4.x ještě před upgradem na J6.

1. Před upgradem postupujte podle všech pokynů v části Plánování (výše).
2. **Zálohujte svůj web.**
3. Aktualizujte všechna rozšíření, která je třeba aktualizovat.
4. Vypněte nebo odinstalujte všechna rozšíření, která nejsou kompatibilní s J6.
5. Zapněte ladění (Globální konfigurace -> karta Systém -> nastavení Systém ladění nastavte na Ano).
6. **Znovu zálohujte svůj web.**
7. **Otestujte zálohu a ujistěte se, že ji lze obnovit.** (Ano, opravdu to udělejte. Budete se cítit lépe.)
8. Přejděte do nabídky Systém -> Aktualizace -> Joomla
![Systémový řídicí panel s vyznačenou položkou Aktualizovat Joomla](../../../en/images/migration/joomla-5-to-6-steps/07-steps-5-to-6-system-dashboard-joomla.png)

9. V horním panelu nástrojů na pravé straně klikněte na tlačítko Možnosti.
![Stránka aktualizace Joomly s vyznačeným tlačítkem Možnosti](../../../en/images/migration/joomla-5-to-6-steps/08-steps-5-to-6-joomla-update.png)

10. Změňte kanál aktualizací na Joomla Next.
![Možnosti aktualizace Joomly s vyznačeným kanálem aktualizací](../../../en/images/migration/joomla-5-to-6-steps/09-steps-5-to-6-joomla-update-options.png)

11. V horním panelu nástrojů klikněte na Uložit a zavřít.
12. Pokud váš server splňuje technické specifikace, zobrazí se následující obrazovka s odkazy v levém postranním panelu na Požadovaná nastavení, Doporučená nastavení a Rozšíření.
![Kontrola před aktualizací s vyznačeným postranním panelem](../../../en/images/migration/joomla-5-to-6-steps/10-steps-5-to-6-pre-update-check-for-6.png)

13. Je velmi pravděpodobné, že Požadovaná nastavení a Doporučená nastavení budou v pořádku, protože tato obrazovka se nezobrazí, pokud vaše prostředí nesplňuje technické požadavky. Rozšíření v pořádku být nemusí. Viz část o Kontrole před aktualizací v Plánování (výše), kde se dozvíte, proč nemusí být zobrazeno zelené zaškrtnutí, i když jsou všechna rozšíření kompatibilní. Testování jste již provedli (že ano?), takže už víte, zda jsou kompatibilní, nebo ne.
14. Plugin Zpětná kompatibilita 6 je v Joomle 5.4.x povolen. Chcete-li provést upgrade na J6, je třeba vypnout plugin Chování – Zpětná kompatibilita.
15. **Pokud jste se v části Plánování (výše) neřídili pokyny pro Zkušební běh, nyní se zastavte, vraťte se do části Plánování a postupujte podle pokynů. Plánování je nejdůležitější součástí tohoto upgradu.**
16. Jakmile si budete jisti, že jsou všechna vaše rozšíření kompatibilní s J6 a že jste upgrade otestovali s dokonalým výsledkem, můžete zaškrtnout tlačítko pro potvrzení upozornění na potenciálně nekompatibilní rozšíření a pokračovat v aktualizaci, v zobrazeném vyskakovacím okně kliknout na OK a poté kliknout na tlačítko Aktualizovat.
![Upozornění s potvrzením varování](../../../en/images/migration/joomla-5-to-6-steps/11-steps-5-to-6-pre-update-warnings.png)

17. Poté vás web znovu požádá o potvrzení, že jste vytvořili zálohu (což jste udělali a otestovali, že ji lze obnovit).
![Stránka Nahrát a aktualizovat na Joomla 6](../../../en/images/migration/joomla-5-to-6-steps/12-steps-5-to-6-upload-and-update.png)

18. Web provede upgrade na J6.
![Stránka s průběhem upgradu](../../../en/images/migration/joomla-5-to-6-steps/13-steps-5-to-6-joomla-update-progress.png)

19. Úspěšný upgrade zobrazí obrazovku podobnou této:
![Stránka Stav aktualizace zobrazující úspěch](../../../en/images/migration/joomla-5-to-6-steps/14-steps-5-to-6-joomla-update-success.png)

20. V pravém horním rohu obrazovky uvidíte, že váš web používá Joomla 6.
21. Otestujte frontend svého webu.
22. Otestujte backend svého webu.
23. Vypněte ladění v nabídce Systém -> Globální konfigurace -> karta Server.
24. V případě potřeby opravte své nové Chytré vyhledávání.
25. Vychutnejte si dobrý nápoj a žasněte nad tím, jak jste úžasní.

## Co když se něco pokazí?

Pokud jste vše předem otestovali, nemělo by se to stát. Je však možné, že se mezi testováním a upgradem něco v prostředí změnilo nebo se změnil kód některého rozšíření.

Protože jste před zahájením zapnuli ladění, měli byste být schopni zjistit rozšíření, které problém způsobuje, a vypnout ho (pokud již nemáte přístup do backendu, může být nutné provést vypnutí v databázi). Tím zajistíte, že váš web bude fungovat, zatímco zjistíte, co se pokazilo, a problém opravíte.

V nejhorším případě obnovte zálohu, abyste měli čas zjistit, co se stalo, v testovacím prostředí.

Nástroj Oprava databáze může vyřešit některé vaše problémy. Přejděte na Systémový řídicí panel a klikněte na Databáze.

![Systémový řídicí panel s vyznačeným odkazem Databáze](../../../en/images/migration/joomla-5-to-6-steps/15-steps-5-to-6-system-dashboard-database.png)

Na stránce Údržba: Databáze se zobrazí případné problémy se strukturou databáze vašeho webu. Zaškrtněte příslušné políčko a poté v horním panelu nástrojů klikněte na tlačítko Aktualizovat strukturu.

![Stránka údržby databáze zobrazující jeden problém](../../../en/images/migration/joomla-5-to-6-steps/16-steps-5-to-6-maintenance-database.png)

## Další místa, kde získat pomoc

- [Fórum Joomla: Rada pro migraci a upgrade 6.x](https://forum.joomla.org/viewforum.php?f=866&sid=47959551fb677ee3690f8b61eece277b)
- [Komunita Joomla na Mattermostu](https://joomlacommunity.cloud.mattermost.com/main/channels/town-square)

*Přeloženo webem openai.com*