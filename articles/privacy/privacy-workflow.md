<!--
{
    "source": "https://docs.joomla.org/J4.x:Privacy_Workflow",
    "title": "Pracovn\u00ed postup ochrany soukrom\u00ed",
    "description": " ",
    "author": ""
}
-->

## Vytvoření žádosti

Zpracování žádostí o osobní údaje je hlavním účelem komponenty ochrany soukromí. Uživatelé mohou požádat o souhrn svých osobních údajů nebo o odstranění všech svých osobních údajů. Žádost může vytvořit ověřený uživatel prostřednictvím formuláře žádosti nebo superuživatel.

V tomto kontextu se uživatelem rozumí jakákoli fyzická osoba nebo organizace, která podala žádost, bez ohledu na to, zda má registrovaný uživatelský účet. Žádosti mohou například správci webu zasílat fyzické osoby nebo organizace, které byly na web přidány jako kontakty.

Osobní údaje jsou založeny na e-mailových adresách a automatizované zpracování je omezeno na rozšíření, která poskytují informace o funkcích ochrany soukromí.

*DŮLEŽITÉ* Aby bylo možné vytvářet a zpracovávat žádosti o informace, váš web MUSÍ být schopen odesílat e-maily, protože vlastník informací musí žádost potvrdit.

### Žádost ověřeného uživatele

Registrovaní uživatelé mohou podat žádost o informace prostřednictvím odkazu v nabídce *Žádost o informace o soukromí*, který je dostupný pouze po přihlášení. Vhodným místem pro takový odkaz je stejná nabídka, ve které se nachází odkaz na webové **Zásady ochrany soukromí**. Často se používá nabídka v zápatí webu. Při podání žádosti o informace musí uživatel uvést:

- Typ žádosti: Export nebo Odstranění vybraný z rozevíracího seznamu.

![privacy workflow user request](../../../cs/images/privacy/privacy-workflow/01-privacy-workflow-user-request.png)

Po odeslání se zobrazí zpráva, že žádost byla přijata a byl odeslán ověřovací e-mail:

![privacy workflow user request accepted](../../../cs/images/privacy/privacy-workflow/02-privacy-workflow-user-request-accepted.png)

nebo že *Vaši žádost o informace se nepodařilo vytvořit. Pro tuto e-mailovou adresu a typ žádosti již existuje aktivní žádost o informace. Chcete-li získat informace o této žádosti, kontaktujte vlastníka webu.*

### Vytvoření superuživatelem

Prostřednictvím stránky **Soukromí: Žádosti o informace** může každý superuživatel vytvořit novou žádost o informace. Toto je jediný způsob, jak vytvořit žádosti o informace pro uživatele, kteří NEMAJÍ účet na webu. Vytvoření žádosti:

- V nabídce administrace vyberte **Uživatelé → Soukromí → Žádosti**.
- Na panelu nástrojů vyberte tlačítko **Nová**.
- Do pole **E-mail** zadejte e-mailovou adresu uživatele.
- V poli **Typ žádosti** vyberte z rozevíracího seznamu možnost Export nebo Odstranění.
- **Uložit a zavřít**.

Po vytvoření již nelze žádost upravovat. Lze ji pouze označit jako neplatnou nebo zpracovat.

## Potvrzení žádosti

Po vytvoření žádosti, bez ohledu na způsob jejího vytvoření, obdrží uživatel e-mail obsahující odkaz na potvrzovací formulář.

![privacy workflow user request confirm](../../../cs/images/privacy/privacy-workflow/03-privacy-workflow-user-request-confirm.png)

Uživatel musí zadat token uvedený v e-mailu a odeslat formulář. Token je platný 24 hodin. Pokud žádost během této doby nebude potvrzena, bude v seznamu žádostí o ochranu soukromí označena jako **Neplatná** a bude nutné podat novou žádost.

Po potvrzení žádosti uživatelem bude superuživatelům odeslán e-mail s informací, že je vyžadována akce.

- V nabídce administrace vyberte **Uživatelé → Soukromí → Žádosti**.
- Žádosti vyžadující akci budou označeny jako **Potvrzené**.

![privacy workflow information requests list](../../../cs/images/privacy/privacy-workflow/04-privacy-workflow-information-requests-list.png)

## Zpracování žádosti o export

Po potvrzení žádosti o export jsou superuživatelům k dispozici dvě akce.

- Exportovat data: Tato akce shromáždí všechna data týkající se subjektu žádosti o informace a vytvoří soubor XML, který bude stažen do vašeho počítače. To je užitečné, protože vlastníkům webu umožňuje zkontrolovat export dat před jeho odesláním uživateli.
- Odeslat export dat e-mailem: Tato akce shromáždí všechna data týkající se subjektu žádosti o informace, vytvoří soubor XML (stejný jako soubor vytvořený akcí Exportovat data) a odešle uživateli e-mail s přiloženým souborem exportovaných dat.

**Důležité:** Akce exportu může shromažďovat pouze data z rozšíření, která podporují ochranu soukromí. Superuživatel, který žádost zpracovává, by proto měl export zkontrolovat a v případě potřeby zahrnout data obsažená v rozšířeních, která ukládají osobní údaje, ale nepodporují ochranu soukromí.

## Zpracování žádosti o odstranění

Po potvrzení žádosti o odstranění je superuživatelům k dispozici pouze jedna akce.

- Odstranit data: Tento proces anonymizuje a/nebo odstraní data související
  se subjektem údajů. Pokud má vlastník informací také registrovaný
  uživatelský účet, tento proces anonymizuje jméno, uživatelské jméno
  a e-mailovou adresu účtu, zablokuje přihlášení k účtu a odhlásí uživatele
  z webu, pokud je v době zpracování žádosti přihlášen.

**Důležité:** Akce odstranění může shromažďovat data pouze z rozšíření,
která podporují ochranu osobních údajů. Superuživatel, který žádost
zpracovává, by proto měl zkontrolovat export a v případě potřeby ručně
anonymizovat nebo odstranit data obsažená v rozšířeních, která ukládají
osobní údaje, ale nepodporují ochranu osobních údajů.

Po výběru tlačítka **Odstranit data** se zobrazí potvrzovací zpráva
**Data odstraněna**, ale seznam Soukromí: Žádosti o informace zůstane
jinak beze změny. Uživatelská data jsou odstraněna nebo anonymizována,
nikoli však data v tabulkách \#\_\_action_logs, \#\_\_messages a
\#\_\_privacy_requests (viz níže).

## Dokončení žádosti

Po zpracování žádosti by měla být označena jako dokončená. Tím se uvede,
že žádost byla vyřízena a není třeba provést žádnou další akci.

- V seznamu **Soukromí: Žádosti o informace** vyberte e-mailovou adresu
  zpracovávané žádosti.
- Ve formuláři **Soukromí: Kontrola žádosti o informace**:
  - Zkontrolujte data.
  - Pokud tak již nebylo učiněno v zobrazení seznamu, vyberte na panelu
    nástrojů příslušné tlačítko **Exportovat**, **E-mail** nebo
    **Odstranit**.
- Na panelu nástrojů vyberte tlačítko **Dokončit** (nebo tlačítko
  **Zneplatnit**, pokud je žádost posouzena jako neplatná).

![kontrola žádosti o informace v rámci pracovního postupu ochrany soukromí](../../../cs/images/privacy/privacy-workflow/05-privacy-workflow-review-information-request.png)

## Nakonec

Odstranění dat z protokolu akcí uživatelů:

- V nabídce správce vyberte **Uživatelé → Protokol akcí uživatelů**.
- Vyhledejte uživatelské jméno nebo e-mailovou adresu odstraněného uživatele.
- Zaškrtněte políčko **Zaškrtnout všechny položky**.
- Na panelu nástrojů vyberte tlačítko **Odstranit**.

Odstranění dat soukromých zpráv a dat žádostí o ochranu soukromí:

- Neexistuje snadný způsob, jak tyto typy dat hromadně odstranit
  přímo z prostředí Joomla. Nejrychlejší metodou je vyhledat uživatelské
  jméno (e-mailovou adresu) v databázi pomocí phpMyAdmin a záznamy tam
  odstranit. Zde je ukázkový snímek obrazovky:

![odstranění pomocí phpMyAdmin v rámci pracovního postupu ochrany soukromí](../../../en/images/privacy/privacy-workflow/06-privacy-workflow-delete-with-phpmyadmin.png)

## Další zdroje

-  [Příručka vývojáře k sadě nástrojů pro ochranu soukromí](https://docs.joomla.org/Special:MyLanguage/J3.x:Integrate_Extensions_with_the_Privacy_Component)

*Přeloženo webem openai.com*