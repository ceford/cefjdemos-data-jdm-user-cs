<!--
{
    "source": "https://docs.joomla.org/J6.x:Workflow_Scenarios_Example_2",
    "title": "P\u0159\u00edklad pracovn\u00edho postupu 2",
    "description": " ",
    "author": ""
}
-->

## Úvod

Tento příklad zahrnuje dva uživatele, Alici a Boba, kteří jsou předsedou,
respektive tajemníkem výboru. Pracovní postup zahrnuje přípravu a schvalování
programů a zápisů ze schůzí výboru. Charlie je členem výboru, který bude mít
přístup k dokumentům výboru, jakmile budou zveřejněny. Pracovní postup používá
pouze frontend.

## Skupiny uživatelů

Nejprve vytvořte nové skupiny uživatelů, všechny jako potomky skupiny *Registered*.

- **Committee** Potomek skupiny *Registered* 
- **Chair** Potomek skupiny *Committee*
- **Secretary** Potomek skupiny *Committee*

![Vlastní skupiny uživatelů](../../../cs/images/workflows/workflow-example-2/01-example-2-user-groups.png)

## Úroveň přístupu uživatelů

- Vytvořte novou úroveň **Committee** a přidejte *Committee* do skupiny User Groups With Viewing Access.
- Na úrovni přístupu *Special* přidejte *Committee* do skupiny User Groups With Viewing Access.

![Úrovně přístupu pro prohlížení](../../../cs/images/workflows/workflow-example-2/02-example-2-viewing-access-levels.png)

## Vytvoření uživatelů

- **Alice** ve skupině *Chair*.
- **Bob** ve skupině *Secretary*.
- **Charlie** ve skupině *Committee*.

## Vytvoření pracovního postupu

- **Name** *Committee Workflow*
- **Description** *Pracovní postup pro přípravu dokumentů výboru.*
- **Permissions**
  - **Committee** Vše nastaveno na *Inherited* Not allowed (zděděno).
  - **Chair** Vše nastaveno na *Allowed* kromě *Delete*. Možná...
  - **Secretary** Vše nastaveno na *Allowed* kromě *Delete* a *Edit State*.

![Seznam pracovních postupů](../../../cs/images/workflows/workflow-example-2/03-example-2-workflows-list.png)

### Vytvoření fází pracovního postupu

- **Draft** 
  - **Note** *Dokumenty v přípravě.* 
  - **Permissions** Vše ponecháno na *Inherited*.
- **Review**
  - **Note** *Dokumenty čekající na schválení.* 
  - **Permissions** Vše ponecháno na *Inherited*.
- **Publish**
  - **Note** *Zveřejněné dokumenty.* 
  - **Permissions** Vše ponecháno na *Inherited*.

![Fáze pracovního postupu](../../../cs/images/workflows/workflow-example-2/04-example-2-stages-committee-workflow.png)

### Vytvoření přechodů pracovního postupu

#### Draft do Review

Jde o běžný přechod vpřed v pořadí fází.

- **Name** *Draft/Review*
- **Transition tab**
  - **Current Stage** *Draft*
  - **Target Stage** *Review*
  - **Note** *Přechod na další fázi.*
- **Transition Actions tab**
  - **Featuring State** *- None Selected -*
  - **Publishing State** *- None Selected -*
- **Notification tab**
  - **Send Notification** *Yes* Příjemci musí mít povolenou možnost *Receive System Emails*,
    aby mohli dostávat e-mailová oznámení. 
  - **Additional Message Text** Něco specifického pro tento pracovní postup?
  - **User Groups** *Chair*
  - **Users** Alternativa k použití skupin uživatelů.
- **Permissions tab** Vše nastaveno na **Inherited**.

#### Review do Draft

Jde o návrat do předchozí fáze v pořadí, který se použije, když předseda
požaduje, aby tajemník provedl další práci. Pole formuláře jsou podobná jako
u přechodu Draft/Review, s výjimkou poznámky a obrácení polí *Current Stage*
a *Target Stage*.

#### Review do Publish

Jde o přechod, který změní stav položky z *Unpublished*
na *Published*. Toto oprávnění má pouze předseda.

- **Name** *Review/Publish*
- **Transition tab**
  - **Current Stage** *Review*
  - **Target Stage** *Publish*
  - **Note** *Konečný přechod ke zveřejnění.*
- **Transition Actions tab**
  - **Featuring State** *- None Selected -*
  - **Publishing State** *Published*
- **Notification tab**
  - **Send Notification** *Yes* Příjemci musí mít povolenou možnost *Receive System Emails*,
    aby mohli dostávat e-mailová oznámení. 
  - **Additional Message Text** *Dokument výboru byl zveřejněn a nyní je k dispozici k prohlížení.*
  - **User Groups** *Committee*
  - **Users** Alternativa k použití skupin uživatelů.
- **Permissions tab**
  - **Secretary** Nastavte možnost *Execute Transition* na *Denied*.

#### Publish do Review

Jde o změnu z fáze Publish zpět do fáze Review. Je to skutečně nutné? Zveřejněný
článek může tajemník nebo předseda stále upravovat. Možná byl dokument výboru
obsahující citlivé údaje zveřejněn omylem.

V případě potřeby vytvořte přechod podobný přechodu *Review do Publish*,
ale s obrácenými fázemi, s nastavením *Transition Actions / Publishing State*
na *Unpublished* a s obecným textem zprávy v poli *Additional Message Text*.

#### Archivace

Jde o přechod provedený v okamžiku, kdy dokument výboru již není potřeba.
V pracovním postupu zůstane ve fázi Publish, ale stav článku se změní
z Published na Archived.

- **Name** *Archive*
- **Transition tab**
  - **Current Stage** *Publish*
  - **Target Stage** *Publish*
  - **Note** *Změna stavu položky z Published na Archived.*
- **Transition Actions tab**
  - **Featuring State** *- None Selected -*
  - **Publishing State** *Archived*
- **Notification tab**
  - **Send Notification** *No* Nejde o přechod, který vyžaduje akci. 
- **Permissions tab**
  - **Secretary** Nastavte možnost *Execute Transition* na *Denied*.

![Přechody pracovního postupu](../../../cs/images/workflows/workflow-example-2/05-example-2-transitions-committee-workflow.png)

## Vytvoření nové kategorie

<div class="alert alert-warning">Tento krok je opravdu důležitý! Nové dokumenty výboru musí být vytvořeny s touto kategorií, jinak převezmou výchozí workflow, jehož změna vyžaduje superuživatele.</div>

- **Název** *Výbor* 
- **Workflow** Ze seznamu workflow vyberte *Workflow výboru*.
- **Oprávnění** 
  - Autor, Editor a Vydavatel: Vše nastaveno na *Nepovoleno* nebo ponecháno na *Nepovoleno (zděděno)*.
  - Výbor: Vše ponecháno na *Zděděno*.
  - Předseda: Vše kromě *Odstranit* nastaveno na *Povoleno*.
  - Tajemník: Vše kromě *Odstranit* a *Upravit stav* nastaveno na *Povoleno*,

## Vytvoření položky nabídky

- **Název** *Dokumenty výboru*
- **Typ položky nabídky** Seznam kategorií
- **Vyberte kategorii** *Výbor*
- **Přístup** *Výbor*

![Položka nabídky dokumentů výboru](../../../cs/images/workflows/workflow-example-2/06-example-2-menu-item.png)

## Kontrola webu

Postupně se přihlaste jako Alice, Bob, Charlie a superuživatel a zkontrolujte, co mohou vidět:

Alice, Bob a Charlie vidí položku nabídky, ale nikdo jiný ji vidět nemůže, dokonce ani 
superuživatel. Po výběru položky nabídky mohou Alice a Bob vidět tabulku 
dokumentů výboru včetně těch, které nebyly publikovány. Charlie může vidět pouze
tabulku publikovaných dokumentů výboru, nebo vysvětlující zprávu, pokud žádné
nebyly publikovány.

Alice a Bob také vidí odkaz Upravit u každého článku a tlačítko **Nový článek**. 
To obvykle používá Bob k vytvoření dokumentu výboru, ale může to udělat i Alice.

![Zobrazení stránky seznamu kategorií dokumentů výboru Bobem](../../../cs/images/workflows/workflow-example-2/07-example-2-committee-papers.png)

### Vytvoření a publikování dokumentu výboru

- Přihlaste se jako tajemník a na stránce *Dokumenty výboru* vyberte tlačítko **Nový článek**.
- Zadejte text a klikněte na *Uložit*. To lze provést během několika relací úprav, třeba v průběhu několika dnů nebo týdnů. Článek zůstane nepublikovaný a ve fázi Koncept, dokud...
- Ve formuláři úprav vyberte kartu *Publikování* a nastavte *Fázi workflow* na
  Spustit přechod **Koncept/Kontrola**. 
- Vyberte **Uložit a zavřít**, čímž přechod spustíte.
- Práce tajemníka je prozatím dokončena a předsedovi výboru byla odeslána zpráva.
- Předseda se přihlásí, zkontroluje dokument připravený ke kontrole a použije přechod 
  **Kontrola/Publikování**, aby dokument *publikoval*. Práce předsedy je prozatím dokončena a členům výboru je odeslána zpráva.
- Členové výboru se mohou přihlásit a získat přístup k publikovanému dokumentu.

*Přeložil openai.com*