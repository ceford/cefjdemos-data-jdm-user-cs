<!--
{
    "source": "https://docs.joomla.org/https:",
    "title": "Osv\u011bd\u010den\u00e9 postupy",
    "description": " ",
    "author": ""
}
-->

## Články o zabezpečení

O zabezpečení Joomly je k dispozici značné množství článků, které sahají
mnoho let do minulosti. Bohužel je mnoho z nich zastaralých a možná
zavádějících. Například existuje série článků Kontrolní seznam zabezpečení, z nichž ne všechny se skutečně
zabývají zabezpečením.

Tento článek vychází z článku v Joomla! Community Magazine od Ahmada Moussy
z dubna 2021.

## Osvědčené postupy pro zabezpečení webu Joomla

Systém pro správu obsahu Joomla (CMS) je na internetu rozšířený díky snadnému používání a oblibě, protože je druhým největším CMS, který byl stažen více než 110 milionkrát. Přestože je Joomla oblíbená, Joomla i všechny ostatní weby, aplikace, e-commerce weby nebo jiné CMS obsahují bezpečnostní rizika. Nelze se jim vyhnout, ale naštěstí může přijetí správných opatření od samého začátku zajistit ochranu vašeho webu.

Připravili jsme pro vás tohoto komplexního průvodce zabezpečením Joomly krok za krokem. Jeho cílem je poskytnout snadno proveditelné kroky ke zvýšení zabezpečení vašeho webu Joomla. Pokud je tedy zabezpečení vašeho webu Joomla před všemi hrozícími útoky na vašem seznamu úkolů, přečtěte si jej. Všechny tipy uvedené v tomto článku mají zajistit, že používáte nejlepší postupy zabezpečení a údržby k ochraně svých nejdůležitějších online aktiv.

## 1. Volte chytrá uživatelská jména a hesla

Při výběru uživatelských jmen a hesel správce Joomly postupujte chytře. Nepoužívejte jako uživatelské jméno „admin“ a zvolte složité heslo. Je to pravděpodobně jeden z nejlepších způsobů, jak posílit zabezpečení Joomly, a paradoxně také jeden z nejjednodušších.

Používání bezpečného hesla je pro dobré zabezpečení Joomly nezbytné. Ujistěte se, že je vaše přihlašovací heslo dostatečně dlouhé (8–14 znaků) a obsahuje písmena, číslice a symboly. Hesla rozlišují velká a malá písmena, takže použití velkých i malých písmen je činí ještě silnějšími. Dále si zvykněte měnit hesla správce alespoň jednou měsíčně.

## 2. Uplatňujte princip nejmenších oprávnění

Ujistěte se, že rozumíte třem odlišným skupinám oprávnění:

1. Správci: Mají nejmenší přístup k administraci Joomly. Mohou vytvářet a upravovat kategorie a články. Mají přístup ke správci médií a mohou nahrávat a odstraňovat média. Nemohou instalovat ani odstraňovat rozšíření.
2. Administrátoři: Mají všechna oprávnění správců a několik dalších oprávnění. Mají přístup ke správě uživatelů, správci nabídek a správci rozšíření. Nemají přístup k nabídce Globální konfigurace Joomly.
3. Superuživatelé: Mají úplný přístup k administraci Joomly. Mají všechna oprávnění správců a administrátorů a také přístup ke globální konfiguraci. Pouze superuživatelé mohou přidávat, upravovat a odstraňovat superuživatele.

Je důležité, abyste tyto role své skupině uživatelů přidělovali pečlivě. Kdokoli s rolí superuživatele může provádět jakoukoli akci v systému Joomla. Pokud delegujete úkoly na člena týmu, který vyžaduje méně oprávnění, přiřaďte jeho účtu popis minimálního přístupu.

## 3. Používejte vícefaktorové ověřování Joomly

Důrazně doporučujeme povolit vícefaktorové ověřování Joomly, které přidává další vrstvu zabezpečení vašeho webu Joomla. Když se tradičně chcete přihlásit na svůj web, musíte zadat uživatelské jméno a heslo, abyste se v systému identifikovali. Největším problémem tohoto přístupu je, že vaše uživatelské jméno a heslo mohou být odcizeny nebo uhodnuty. Proto mohou zásuvné moduly vícefaktorového ověřování Joomly chránit váš web před hackery přidáním druhé vrstvy zabezpečení. Po zadání uživatelského jména si můžete vybrat z pěti různých metod.

## 4. Omezte přístup k administraci Joomly

Protože se jedná o citlivý zdroj, je rozumné omezit přístup k administraci Joomly pomocí filtrování IP adres. Totéž lze provést u dalších citlivých složek Joomly podle níže uvedených kroků:

Krok 1: Nejprve vytvořte soubor .htaccess, pokud již v adresáři, který chcete chránit, neexistuje.

Krok 2: Do souboru .htaccess přidejte následující kód:
    ```
    Order Deny, Allow
    Deny from all
    Allow from xx.xx.xx.xx
    ```

Krok 3: Namísto xx.xx.xx.xx zadejte vyhrazenou IP adresu, ze které chcete povolit přístup.

Další informace o omezení přístupu k adresáři podle IP adresy pomocí
htaccess naleznete v tomto článku
dokumentace Joomly!. Můžete také použít bezpečnostní rozšíření, která mohou omezit přístup k administraci Joomly pomocí funkce filtrování IP adres a obsahují mnoho dalších funkcí posilujících zabezpečení vašeho webu Joomla.

## 5. Používejte zabezpečená připojení FTP

Zajistěte, aby připojení používaná pro přístup k souborům vašeho webu Joomla byla zabezpečená. Pokud to váš poskytovatel hostingu umožňuje, měli byste používat šifrování SFTP nebo SSH. Pokud používáte FTP klienta, výchozí port pro SFTP je obvykle 22.

Někteří FTP klienti ukládají hesla ve vašem počítači v prostém textu nebo v zakódované podobě. Dokonce i některá zakódovaná hesla lze převést zpět do původní podoby. Důrazně doporučujeme neukládat hesla FTP v klientovi, abyste předešli napadení.

## 6. Pravidelně zálohujte

Ušetřete čas tím, že se připravíte na nejhorší možný scénář pro případ napadení vašeho webu. Proto se doporučuje vytvořit kompletní funkční zálohu vašeho webu Joomla. Funkční záloha může po kybernetickém útoku obnovit váš web během několika minut.

Dvě hlavní součásti zálohy jsou:

- Jádro Joomla a další důležité soubory
- Databáze

Také způsoby zálohování mohou být flexibilní. Zálohu můžete vytvořit dvěma způsoby – ručně a automaticky, jak je popsáno níže:

### Ruční postup

Ruční záloha webu Joomla vyžaduje dvě součásti: soubory a databázi. Chcete-li zálohovat soubory a složky Joomla, použijte FTP nástroj nebo správce souborů, pokud využíváte hosting třetí strany.

FTP klienti mohou stahovat všechny soubory po jednom do vašeho lokálního počítače. Tento proces však může být pomalý. Po stažení souborů zkomprimujte složku do jediného souboru ZIP a poté jej chraňte heslem.

Databázi lze zálohovat exportováním její kopie do počítače. Přihlaste se do databáze, kterou chcete exportovat, pomocí phpMyAdmin. Klikněte na název databáze na levé straně stránky. Po kliknutí na databázi Joomla se zobrazí obrazovka s kartou označenou „Export“. Vyberte kartu Export a poté klikněte na tlačítko označené „Go“. Následně ji uložte na bezpečné místo.

### Automatický postup

S automatickým zálohováním může pomoci rozšíření Joomla, například Akeeba Backup. Po stažení z oficiálních stránek vývojáře nainstalujte rozšíření Akeeba Backup na svůj web Joomla. Po dokončení instalace otevřete nástěnku rozšíření a poté zálohujte svůj web. Po dokončení zálohování budete přesměrováni na stránku. Zde klikněte na „Manage Backups“. Otevře se stránka obsahující všechny zálohy. Z této stránky můžete zálohu stáhnout a uložit ji lokálně.

## 7. Udržujte svůj web Joomla aktualizovaný

Aktualizace vašeho webu Joomla může zvýšit jeho bezpečnost a stabilitu. Ne všechny aktualizace jsou navíc aktualizacemi celé verze webu; některé mohou být menší a představovat pouze opravy chyb, zatímco jiné jsou aktualizacemi verze.

Joomla má specializovaný bezpečnostní tým, který je známý rychlým vydáváním oprav. Pokud svůj web Joomla neopravujete, může se stát zranitelným vůči útokům hackerů.

Chcete-li zkontrolovat, zda jsou pro váš web k dispozici aktualizace, můžete postupovat následovně:

Krok 1: Přihlaste se ke svému webu Joomla jako správce

Krok 2: Poté přejděte na Components>Joomla Update

Krok 3: Joomla nyní zkontroluje, zda je k dispozici nová aktualizace. Pokud se zobrazí nová aktualizace, jednoduše klikněte na možnost „Install the Update“.

Před aktualizací na novější verzi Joomla je třeba zkontrolovat některé věci:

- Aktualizace šablon: Zkontrolujte, zda jsou vaše šablony Joomla kompatibilní s novější verzí Joomla. Pokud nejsou, požádejte autora šablony o jejich aktualizaci nebo použijte alternativu.
- Aktualizace rozšíření: Ověřte a ujistěte se, že všechna rozšíření Joomla jsou kompatibilní s novější verzí Joomla. Odstraňte všechna, která kompatibilní nejsou. Chcete-li rozšíření aktualizovat, přejděte na Extensions>Manage a klikněte na update.
- Vymazání mezipaměti: Po aktualizaci na novější verzi Joomla vymažte mezipaměť svého webu Joomla. To lze provést pomocí vestavěné funkce Joomla.

## 8. Používejte důvěryhodná rozšíření a šablony třetích stran:

Pro dosažení optimální úrovně zabezpečení Joomla se doporučuje používat na webu minimální počet rozšíření. Používání nedůvěryhodných rozšíření nebo šablon třetích stran může představovat bezpečnostní rizika a ovlivnit výkon vašeho webu Joomla. Ne všechna rozšíření třetích stran jsou bez problémů; pokud se můžete používání rozšíření třetí strany vyhnout, učiňte tak! Vybírejte a používejte profesionální rozšíření a šablony od renomovaných společností a udržujte je aktualizované, abyste svůj web ochránili.

## 9. Aktualizujte verzi PHP svého webu Joomla

Chraňte svůj web před různými hackerskými útoky a posilte jeho zabezpečení Joomla aktualizací verze PHP vašeho webu na nejnovější stabilní vydání. Ujistěte se, že vyberete verzi PHP kompatibilní s vašimi šablonami a rozšířeními Joomla, abyste předešli nefunkčnosti webu. Verzi PHP lze aktualizovat různými způsoby. Hlavní z nich jsou popsány v článku v zářijovém vydání časopisu Joomla Community Magazine 2020: Jak aktualizuji svou verzi PHP?.

## 10. Posílení bezpečnostních hlaviček HTTP

Důrazně doporučujeme implementovat nebo aktualizovat bezpečnostní hlavičky HTTP, protože poskytují vašemu webu Joomla další vrstvu zabezpečení tím, že pomáhají zmírňovat útoky a bezpečnostní zranitelnosti. Obvykle vyžadují pouze malou změnu konfigurace webového serveru. Tyto hlavičky určují, jak se má váš prohlížeč chovat při zpracování obsahu vašeho webu. Níže je uvedeno šest běžných bezpečnostních hlaviček HTTP, které byste měli zkontrolovat:

- Content-Security Policy
- X-XSS-Protection
- Strict-Transport-Security
- X-Frame-Options
- Public-Key-Pins
- X-Content-Type

## 11. Použití bezpečnostního rozšíření Joomla

Je nutné omezit počet pokusů o přihlášení do administrace Joomla, abyste zabránili útokům hrubou silou na svůj web Joomla. Toho lze dosáhnout pomocí různých bezpečnostních rozšíření Joomla, která chrání administraci vašeho webu před hackerskými útoky. Taková rozšíření můžete najít v kategorii bezpečnostních rozšíření Joomla.

## 12. Výběr zabezpečeného poskytovatele hostingu

Ujistěte se, že vámi vybraný poskytovatel hostingu implementuje bezpečnostní opatření pro Joomla. Pokud zvolíte sdílený hosting, ujistěte se, že je s ohledem na bezpečnost Joomla implementováno dělení do podsítí. Zakoupení levného sdíleného hostingu nemusí být ideálním začátkem, protože váš web bude pomalejší, bude vystaven spamu kvůli „špatnému sousedství“ webů s nízkou reputací a může být napaden, pokud budou napadeny jiné weby. Při výběru hostingového tarifu také zkontrolujte různé parametry, jako jsou možnosti přizpůsobení, podpora, recenze apod.

## 13. Použití SSL ke zvýšení bezpečnosti Joomla

Důrazně doporučujeme nainstalovat na svůj web certifikát SSL (Secure Socket Layer), protože zašifruje komunikaci mezi vaším webem Joomla a prohlížeči návštěvníků. Získejte certifikát SSL od ověřené certifikační autority a ujistěte se, že veškerý provoz HTTP je přesměrován na HTTPS. Za tímto účelem přidejte do souboru .htaccess následující kód:

```
# Redirect HTTP to HTTPS
RewriteEngine On RewriteCond %{HTTPS} off
RewriteCond %{HTTP:X-Forwarded-Proto} !https
RewriteRule ^(.*)$ https://%{HTTP_HOST}%{REQUEST_URI} [L,R=301]
```

## 14. Pravidelný bezpečnostní audit Joomla

Je nesmírně důležité odhalit zranitelnosti dříve, než tak učiní hacker, abyste udrželi svůj web Joomla v bezpečí. Toho lze dosáhnout výběrem profesionálního nástroje pro bezpečnostní audit, který vám může ušetřit mnoho času při správě webů. Důkladné bezpečnostní audity jsou skvělým způsobem, jak zvýšit zabezpečení Joomla. Mnoho služeb to zajišťuje automatizací úkolů, jako je vytváření záloh webu, vyhledávání známek narušení a hromadná aktualizace důvěryhodných rozšíření. Mohou také kontrolovat, zda váš web používá osvědčené bezpečnostní postupy, a provádět hloubkovou kontrolu s cílem vyhledat potenciální bezpečnostní hrozby. Tyto služby využívají optimalizovanou kombinaci ručních a automatizovaných mechanismů k odhalení zranitelností na vašem webu Joomla.

## 15. Kontrola zpráv po instalaci

Důrazně doporučujeme přečíst si všechny zprávy po instalaci, protože tým Joomla vám poskytuje důležité informace, které vyžadují vaši pozornost po aktualizaci nebo po první instalaci Joomla. Tyto zprávy většinou obsahují bezpečnostní konfigurace Joomla nebo změny souborů, které je třeba provést ručně a které aktualizace nemůže změnit.

## 16. Seznámení s ohroženými rozšířeními

Vždy kontrolujte web Seznamu ohrožených rozšíření a jeho stránky na sociálních sítích, abyste měli přehled o nejnovějších bezpečnostních rizicích a možných opravách. Doporučujeme odinstalovat každé rozšíření uvedené v Seznamu ohrožených rozšíření, u kterého není známa žádná oprava. Jakmile je pro vaše ohrožené rozšíření k dispozici oprava, nezapomeňte jej aktualizovat. Pokud váš web používá ohroženou verzi rozšíření, pro kterou není k dispozici opravná aktualizace, doporučujeme toto rozšíření nahradit.

## Závěr

Protože riziko bude vždy existovat, zůstane zabezpečení Joomla nepřetržitým procesem, který vyžaduje časté vyhodnocování možných vektorů útoku. Vlastníci a správci webů by měli zabezpečení svých webů neustále zlepšovat, aby snížili riziko narušení bezpečnosti.

*Přeloženo webem openai.com*

