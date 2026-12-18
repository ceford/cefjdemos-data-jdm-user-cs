<!--
{
    "source": "https://docs.joomla.org/Joomla_3.x_to_4.x_Step_by_Step_Migration",
    "title": "Joomla 3 na 4 krok za krokem",
    "description": " ",
    "author": ""
}
-->

## Úvod

**Varování:** Tato příručka předpokládá, že začínáte s Joomlou 3.10.x. Pokud
používáte starší verzi, před přechodem na Joomlu 4 nejprve proveďte upgrade
na Joomlu 3.10. Není kam spěchat. Ujistěte se, že všechna vaše rozšíření jsou
připravena pro Joomlu 4.x. Joomla 3.10.x je podporována do 16. srpna 2023.

Následují podrobné pokyny k migraci webu ve verzi 3.10.x
na Joomlu! 4.x. Existují stovky různých scénářů, ale tento postup
vám poskytne základní kroky, které je třeba provést. Velmi složité migrace
budou pravděpodobně důsledkem nainstalovaných rozšíření třetích stran. Doporučujeme
kontaktovat vývojáře rozšíření třetích stran nainstalovaných na vašem webu Joomla
a požádat je o doporučený postup migrace jejich
rozšíření.

## Krok za krokem

### Nastavení vývojového prostředí

1.  Než budete pokračovat, ujistěte se, že používáte nejnovější verzi Joomla
    3.10.x.
2.  Vytvořte zálohu svého aktivního webu ve verzi 3.10.x. Můžete použít doporučený nástroj
    (viz *Doporučené nástroje* v dolní části stránky), nebo to můžete provést
    ručně.
    -  [Základy zálohování webu Joomla!](https://docs.joomla.org/Special:MyLanguage/Backup_Basics_for_a_Joomla!_Web_Site)
    -  [Jaké jsou doporučené postupy pro zálohování webu?](https://docs.joomla.org/Special:MyLanguage/What_are_the_best_practices_for_site_backups%3F)
3.  Než budete pokračovat, ujistěte se, že vaše prostředí splňuje
    [technické požadavky pro Joomlu 4](https://downloads.joomla.org/technical-requirements).
4.  Vytvořte novou databázi a nového uživatele, do kterých obnovíte svůj web ve verzi 3.10.x.
5.  Vytvořte testovací web nebo pracovní prostředí a obnovte
    záložní kopii svého webu ve verzi 3.10.x na jednom z následujících míst:
    - Subdoména.
    - Podadresář.
    - Lokální zařízení. Joomla obsahuje podrobný návod k instalaci
      XAMPP. Vhodnými alternativami jsou však také [WAMP](https://www.wampserver.com/en/),
      [MAMP](https://www.mamp.info/en/windows/) a
      [LAMP](https://sourceforge.net/projects/lampas/).
    - Nový hostingový účet s dočasnou doménou v kořenovém adresáři. (Pokud
      byste během migrace chtěli změnit poskytovatele hostingu.)
      - Obnovení webu na lokálním zařízení.
        Viz [Instalace Joomly lokálně](https://docs.joomla.org/Special:MyLanguage/Installing_Joomla_locally)
        a [Nastavení pracovní stanice pro vývoj v Joomle](https://docs.joomla.org/Special:MyLanguage/Setting_up_your_workstation_for_Joomla_development).
      - Obnovení webu pomocí nástroje uvedeného v dolní části stránky.
        (Přečtěte si dokumentaci pro vývojáře.)
6.  V testovacím prostředí aktualizujte svou instalaci Joomla! 3.10.x na
    nejnovější opravné vydání.
7.  Ujistěte se, že máte databázové schéma aktualizované na nejnovější
    verzi 3.10.x; přejděte na kartu **Správce rozšíření → Databáze**. Pokud vaše schéma není aktuální, jak je znázorněno na
    následujícím obrázku, klikněte na tlačítko **Opravit**:
![databáze rozšíření Joomla 3](../../../en/images/migration/joomla-3-x-to-4-x-step-by-step-migration/01-admin-extension-database-fix.png)

8.  Vyprázdněte koš: Máte v koši nějaké články? Pokud ano, odstraňte
    je (a případná média, která s nimi mohou souviset, pokud se nepoužívají
    jinde na webu). Články (stejně jako kategorie a položky nabídek)
    ponechané v koši mohou způsobit problémy a migrace nemusí proběhnout bez chyb.
9.  Otestujte.
10. Znovu vytvořte zálohu.

### Posuďte každé rozšíření

Při plánování jste určili, která rozšíření třetích stran zůstanou nebo budou
odstraněna a jak budou migrována. V této části průvodce krok za krokem budete
intenzivně používat dvě různé části webu: *Kontrola před aktualizací* v části
**Komponenty → Aktualizace Joomla!** a **Rozšíření → Spravovat → Spravovat**. Projdete
každé rozšíření nainstalované na svém webu. Určíte, zda je třeba je aktualizovat
na nejnovější verzi, nebo odinstalovat. Další podrobnosti najdete v části
[Kontrola před aktualizací](https://docs.joomla.org/Special:MyLanguage/:Pre-Update_Check).

1.  Pomocí **Kontroly před aktualizací**. Chcete-li použít Kontrolu před
    aktualizací, musíte nastavit komponentu Aktualizace Joomla! na
    Joomla 4. Postupujte takto:
2.  Přejděte do části **Komponenty → Aktualizace Joomla**. Měla by se zobrazit
    zpráva, že nebyly nalezeny žádné aktualizace. Pokud tomu tak není,
    aktualizujte Joomla na nejnovější verzi (musí být 3.10.x) a proveďte test.
    Poté vytvořte další zálohu. Klikněte na tlačítko Možnosti v pravém horním
    rohu.
3.  V rozevíracím seznamu pro kanál aktualizací vyberte *Joomla Next*.
![výběr kanálu v možnostech aktualizace](../../../en/images/migration/joomla-3-x-to-4-x-step-by-step-migration/02-update-options-channel.png)

4.  Klikněte na **Uložit a zavřít**
5.  Nyní uvidíte nainstalovanou verzi Joomla, nejnovější verzi Joomla!
    a URL adresu balíčku aktualizace. Joomla vám znovu zobrazí požadavky
    pro Joomla 4. Pokud zjistí, že máte nekompatibilní systém nebo rozšíření,
    oznámí vám to zde. Věnujte chvíli kontrole této stránky.
![aktualizace na verzi 4 – kontrola před aktualizací](../../../en/images/migration/joomla-3-x-to-4-x-step-by-step-migration/03-update-to-4-pre-update-check.png)

    <div class="alert alert-warning"><strong>Upozornění:</strong> V tuto chvíli NEAKTUALIZUJTE na Joomla! 4.
    Toto slouží pouze k přípravě rozšíření třetích stran a zajištění kompatibility webu s Joomla! 4.</div>
6.  Prohlédněte si Kontrolu před aktualizací a Kontrolu rozšíření před
    aktualizací na kartě Kontrola před aktualizací komponenty Aktualizace Joomla.
    Pokud je zde uvedeno nějaké rozšíření, které není součástí vašeho plánování,
    přidejte je do seznamu rozšíření, která je třeba prověřit.
7.  Pokud jste v minulosti migrovali z Joomla! 2.5 na 3.x, mohou zde zůstat
    některá rozšíření, která je třeba odstranit. Následující rozšíření z verze
    2.5 nebo 3.x je třeba před aktualizací na Joomla 4 odinstalovat:
    - plg_content_geshi
    - Šablona administrace Bluestork
    - Beez_20
    - Beez5
    - Atomic
    1.  Pokud jde o šablony, odinstalujte všechny základní šablony frontendu
        nebo backendu kromě Protostar a Beez3 (šablony frontendu) a Isis nebo
        Hathor (šablony administrace). **POZNÁMKA:
        Protostar NENÍ kompatibilní s Joomla 4**. Při migraci zmizí. Budete
        muset mít jednu šablonu vybranou jako *výchozí* a můžete použít Protostar
        nebo Beez3. Protostar při migraci na Joomla 4.x zmizí.
    2.  Pokud narazíte na další soubory, které je třeba odinstalovat,
        přidejte je na tuto stránku. Jedná se o wiki, takže na tuto stránku může
        přidávat kdokoli. Předem děkujeme za vaši službu.
8.  Všimněte si značek označujících, zda je rozšíření kompatibilní, či nikoli.
    Tyto značky obecně informují pravdivě, pokud uvádějí Ne nebo Ano.
    Pokud uvádějí *Chybějící značka kompatibility*, znamená to, že vývojář
    rozšíření ve svém rozšíření značku nepoužil, takže nevíme, zda je
    s Joomla 4 kompatibilní. Ověřte to u vývojáře.
9.  **Aktualizujte rozšíření:** aktualizujte všechna rozšíření, která si chcete
    na webu ponechat. V Joomla! 3.10.x můžete přejít do části
    **Správce rozšíření → karta Aktualizace** a kliknout na **Vyhledat aktualizace**.
    Tím se na kartě Spravovat ve sloupci Verze zobrazí tip s informacemi
    o kompatibilitě z backendu. Tato funkce podporuje pouze rozšíření, která se
    aktualizují prostřednictvím karty Aktualizace ve Správci rozšíření. Pokud máte
    nainstalovaná rozšíření, která aktualizaci rozšíření Joomla nepoužívají,
    je třeba je ručně posoudit, jak je podrobně popsáno níže. Totéž platí
    pro rozšíření, která tip zobrazují. Stále budete muset u vývojáře rozšíření
    ověřit typ balíčku a migrační cestu, abyste zjistili, jak provést
    aktualizaci/migraci.
10. Prověřte a odinstalujte rozšíření: přejděte do části
    **Správce rozšíření → Spravovat**
11. Kliknutím na tlačítko *Nástroje vyhledávání* zobrazíte možnosti filtrování
12. V rozevíracím seznamu *Vybrat typ* vyberte položku Balíček.
![stránka správy rozšíření](../../../en/images/migration/joomla-3-x-to-4-x-step-by-step-migration/04-extensions-manage.png)

    <div class="alert alert-info">Nejprve se doporučuje vybrat možnost Balíček,
    protože pokud je v balíčku něco, co potřebujete odinstalovat, automaticky
    se současně odinstalují přidružené moduly, pluginy nebo cokoli dalšího v balíčku.</div>
13. Odinstalujte všechny balíčky, které již nejsou potřeba nebo nebudou
    migrovány na Joomla 4.
14. Tento postup projděte znovu na kartě Spravovat pro všechny typy
    v rozevíracím seznamu: Komponenta, Soubor, Jazyk, Knihovna, Modul, Plugin.
    a šablonu. Pokud autor uvádí Joomla! Project, ponechte tato rozšíření
    beze změny. U všech ostatních se ujistěte, že odinstalujete ta, která se
    nepoužívají nebo nejsou kompatibilní s Joomla! 4.x.
    <div class="alert alert-danger"><strong>POZNÁMKA!</strong> Nebudete
    moci odinstalovat žádnou šablonu, která je nastavena jako výchozí. Budete
    muset vybrat šablonu podporovanou jádrem, například Beez3 nebo
    Protostar, a poté šablonu odinstalovat, pokud to potřebujete.
    <em>Ještě jedna připomínka:</em> <strong>Protostar není kompatibilní s
    Joomla 4</strong>. Po migraci zmizí. Její nastavení jako výchozí vás
    pouze dostane k Joomla 4.x.</div>
15. Poznamenejte si všechny aktuálně používané verze balíčků a komponent,
    které si na webu ponecháte. Pro pozdější použití je můžete zkopírovat
    a vložit do dokumentu.
16. U všech rozšíření, která si ponecháváte, ale která nelze aktualizovat
    jedním kliknutím pomocí Správce rozšíření (**Extensions → Manage → Update**),
    aktualizujte všechna rozšíření na nejnovější verze.
17. Před aktualizací a v jejím průběhu si ověřte, zda mají rozšíření v rámci
    stejného balíčku verze 3.10.x i 4.x. Pokud ano, bude možné je
    *aktualizovat jedním kliknutím*. Pokud ne a verze 3.10 a 4.x mají
    odlišné balíčky, je třeba posuzovat je případ od případu. Obvykle
    spadají do jednoho z následujících scénářů:
    - Rozšíření má samostatné balíčky, ale při aktualizaci na 4.x tuto
      skutečnost automaticky rozpoznají a budou nadále fungovat. Ujistěte se,
      že to vývojář potvrzuje.
    - Rozšíření má samostatné balíčky, které je nutné v 3.10.x odinstalovat
      a po migraci webu nainstalovat verzi pro Joomla 4.x. Příkladem může
      být zásuvný modul obsahu. V 3.10.x jej lze velmi snadno odinstalovat
      a poté jej znovu nainstalovat v 4.x.
    - Podrobnější informace o šablonách naleznete v části
      [Úvahy týkající se šablon](https://docs.joomla.org/Special:MyLanguage/Template_Considerations_During_Migration)
      a v části
      [Převod šablony z předchozí verze Joomla!](https://docs.joomla.org/J3.x:Converting_A_Previous_Joomla!_Version_Template)

#### Poznámky k vyhledávání (com_search)

Vyhledávání (com_search) bude v Joomla 4.x odděleno. Vyhledávání
(com_search) bude migrováno do Joomla 4. Po migraci je budete muset
aktualizovat na verzi pro Joomla 4.x prostřednictvím com_installer. Nadále
bude udržováno, ale spíše stejným způsobem jako rozšíření třetí strany,
tedy prostřednictvím aktualizací přes com_installer. Do budoucna se
doporučuje používat inteligentní vyhledávání (com_finder). Vyhledávání je
stále dostupné v [adresáři rozšíření Joomla](https://extensions.joomla.org/category/official-extensions/).

#### Poznámky k webovým odkazům

Webové odkazy byly odděleny již v Joomla 3.4. Pokud se na webu ve verzi 2.5
používaly, migrační proces by to zaznamenal a migroval komponentu Weblinks
i data. Při migraci z 3.10.x na 4.x to bude stejné. Komponenta je stále
dostupná a udržovaná v JED v části
[Oficiální rozšíření](https://extensions.joomla.org/category/official-extensions).

#### Poznámky k zastaralému směrování

Zastaralé směrování nebude v Joomla 4.x dostupné. K dispozici bude pouze
moderní směrování. Při migraci, pokud používáte zastaralé směrování,
systém je automaticky změní na moderní směrování. Po migraci na Joomla
4.x a *před uvedením webu do ostrého provozu* byste měli na webu spustit
kontrolu nefunkčních odkazů.

### Přechod na Joomla! 4.x

Jakmile aktualizujete nebo odinstalujete rozšíření třetích stran
tak, aby ve vaší instalaci zůstala pouze ta, která jsou kompatibilní
s Joomla! 4, pokračujte následujícími kroky:

1. Přejděte do **Systém → Globální konfigurace → karta Server**
    a změňte Hlášení chyb z možnosti Výchozí systému na Maximální.
    Nezapomeňte kliknout na Uložit a zavřít.
![globální konfigurace systému, karta Server](../../../en/images/migration/joomla-3-x-to-4-x-step-by-step-migration/05-system-global-configuration-server-tab.png)

2. Proveďte další zálohu.
3. Přejděte do **Komponenty → Aktualizace Joomla**. (Mělo by být uvedeno,
    že nebyly nalezeny žádné aktualizace. Pokud tomu tak není, aktualizujte
    Joomla na nejnovější verzi a proveďte test. Poté vytvořte další zálohu.)
    Klikněte na tlačítko Možnosti v pravém horním rohu.
4. V rozevíracím seznamu Aktualizační kanál vyberte *Joomla Next*.
![výběr aktualizačního kanálu v komponentě Aktualizace Joomla](../../../en/images/migration/joomla-3-x-to-4-x-step-by-step-migration/06-update-select-channel.png)

5. **Uložit a zavřít**.
6. Nyní uvidíte nainstalovanou verzi Joomla, nejnovější verzi Joomla!
    a URL balíčku aktualizace. Joomla vám znovu zobrazí požadavky pro
    Joomla 4. Pokud zjistí, že máte nekompatibilní systém nebo rozšíření,
    zobrazí vám to zde. Věnujte chvíli kontrole této stránky.
![kontrola aktualizace Joomla 4](../../../en/images/migration/joomla-3-x-to-4-x-step-by-step-migration/07-update-check.png)

7. Pokud se aktualizace nezobrazuje, přejděte do **Správce rozšíření → Aktualizace**
    a na panelu nástrojů klikněte na Vyprázdnit mezipaměť. Nyní by se měla
    zobrazit aktualizace na Joomla! 4.
8. Držte si palce a ujistěte se, že máte k dispozici zálohu pro případ
    potíží.
9. Klikněte na tlačítko Instalovat aktualizaci.
10. Uvařte si čaj, zatímco se ukazatel průběhu načítá až do úplného
    zezelenání. Doba trvání závisí na vašem webu, internetovém připojení
    a rychlosti serveru. Proces trvá přibližně dvě minuty. Po dokončení
    aktualizace budete pravděpodobně odhlášeni z administrace.
    Znovu se přihlaste. Dvakrát.
11. Pokud vše proběhne správně, zobrazí se vám zcela nový vzhled
    administračního panelu.
![domovský panel Joomla 4 nebo 5](../../../en/images/migration/joomla-3-x-to-4-x-step-by-step-migration/08-j4-home-dashboard.png)

12. Přejděte do **Systém → Údržba → Databáze** a klikněte na *Opravit*,
    pokud se zobrazí nějaké chyby.
13. V části **Systém → Instalace → Objevit** zkontrolujte, zda jsou k instalaci
    nějaká rozšíření. (Neměla by tam žádná být!)
14. Přejděte na úvodní stránku svého webu a zkontrolujte, zda se zobrazuje,
    i když nepoužívá správnou šablonu. Pokud ano, pokračujte. Pokud ne,
    podívejte se na běžné chyby během migrace.
15. Proveďte zálohu.
16. Nainstalujte novou šablonu nebo jiná rozšíření, pokud je potřebujete
    nainstalovat. Zálohujte často.
17. Nakonfigurujte je. Zálohujte často.
18. Spusťte kontrolu nefunkčních odkazů a opravte všechny nefunkční odkazy.
19. Vše otestujte. Zálohujte často.
20. Pokud vše funguje podle očekávání, změňte Hlášení chyb zpět na Výchozí
    systému (**Systém → Globální konfigurace → karta Server**).
    Nezapomeňte kliknout na **Uložit a zavřít**.

### Uvedení webu Joomla! 4.x do provozu

1.  Až budete připraveni web uvést do provozu, naposledy zazálohujte svůj
    web ve verzi 3.10. Pokud chcete, obnovte jej v podadresáři nebo
    subdoméně.
2.  Zazálohujte svůj web Joomla! 4.x a přesuňte jej nebo obnovte do kořenového
    adresáře (případně změňte jmenné servery, pokud jste jej vytvářeli
    na dočasné doméně v kořenovém adresáři nového hostingového účtu).
3.  Znovu proveďte test.
4.  POKUD jste v minulosti provedli bezpečnostní změny v souboru .htaccess,
    možná budete muset změnit jeden řádek (nebo více řádků), abyste mohli
    aktualizovat na další verzi Joomla 4. Přejděte na stránku
    [Změny souboru Htaccess po Joomla 4](https://docs.joomla.org/Htaccess_changes_after_joomla4.0.4)
    a zjistěte, zda je nutné soubor změnit.
5.  Během několika dnů odstraňte ze serveru web Joomla! 3.10, pokud jste
    neupravili soubor *robots.txt* tak, aby blokoval roboty vyhledávačů.
6.  Odstraňte všechny vývojové weby, na kterých jste pracovali, nebo je
    udržujte aktuální, pokud používají současnou verzi, abyste odradili
    pokusy o napadení serveru.

Pokud se na webu ve verzi 3.10 během migrace na 4.x změnila data,
budete je před uvedením webu do provozu chtít přenést na web ve verzi
4.x. Můžete to provést ručně (zachovejte stejné identifikátory uživatelů –
postupujte ve stejném pořadí) nebo pomocí
[rozšíření třetí strany](https://extensions.joomla.org/category/migration-a-conversion/data-import-a-export%20transfer%20tool/third-party%20extension/).

## Doporučené nástroje

- [Akeeba Backup](http://extensions.joomla.org/extensions/access-a-security/site-security/backup/1606)
  je velmi oblíbený nástroj pro zálohování a obnovu.
- Další [nástroje pro zálohování](https://extensions.joomla.org/tags/backup/).

*Přeložil openai.com*