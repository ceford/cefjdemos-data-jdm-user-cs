<!--
{
    "source": "https://docs.joomla.org/J4.x:Switching_Templates",
    "title": "P\u0159ep\u00edn\u00e1n\u00ed \u0161ablon",
    "description": " ",
    "author": ""
}
-->

## Šablony webu a administrace

Joomla 4 obsahuje jednu šablonu webu, Cassiopeia, a jednu šablonu
administrace, Atum. Další šablony můžete získat od dodavatelů šablon
třetích stran, bezplatně i za poplatek, a můžete si vytvořit
vlastní šablony, nejjednodušeji jako podřízené šablony.

Je nepravděpodobné, že budete chtít používat alternativní šablonu
administrace, proto se tento článek zabývá pouze alternativními
šablonami webu. Pro ilustraci byla vytvořena podřízená šablona se
zeleným motivem, jak je popsáno v článku o podřízených šablonách.
Na webu použitém pro ilustraci jsou také nainstalována testovací
ukázková data.

## Výchozí styl šablony

Jedna z vašich šablon musí být označena jako výchozí. Používá se pro
všechny stránky s výjimkou jednotlivých stránek, které určují
alternativní šablonu. Nastavení výchozí šablony:

- V nabídce administrace vyberte **Systém → panel Šablony → Styly šablon webu**.
- Vyberte jedno z tlačítek ve sloupci Výchozí.

![stránka se seznamem stylů šablon webu](../../../en/images/template-tips/switching-templates/01-switch-templates-styles-list.png)

Podívejte se na svůj web a ověřte, že všechny stránky používají
výchozí šablonu.

## Použití alternativního stylu

Joomla umožňuje vybrat styl pro konkrétní stránku v přiřazení její
položky nabídky. Výběr lze provést z formuláře stylu šablony nebo
z formuláře úpravy nabídky. Obě metody vedou ke stejnému výsledku.
První metoda je praktičtější pro výběr skupiny položek nabídky
patřících do stejné nabídky.

### Metoda přiřazení nabídky šabloně

Ze seznamu Šablony: Styly:

- Vyberte styl, který **není** nastaven jako výchozí. Žlutá hvězdička
  označuje výchozí styl.
- Vyberte kartu Přiřazení nabídky.
- Vyberte jednotlivé položky nabídky nebo přepněte všechny položky
  v nabídce.
- Uložte

![stránka úpravy stylu šablony s kartou přiřazení nabídky](../../../en/images/template-tips/switching-templates/02-switch-templates-styles-edit-style-menu-assignment.png)

V tomto příkladu byly vybrány všechny položky nabídky v nabídce
`Main Menu Testing`. Vraťte se na svůj web a vyberte libovolné položky
nabídky, které mají používat vybranou šablonu.

### Metoda Podrobnosti nabídky

Tato metoda se používá k nastavení šablony pro jednotlivé položky nabídky.

- V nabídce administrace vyberte **Nabídky → \[Název nabídky\]**.
- Výběrem odkazu položky nabídky ve sloupci Název otevřete formulář úprav.
- V poli **Styl šablony** vyberte požadovaný styl šablony.
- Uložte

![formulář úpravy položky nabídky se zobrazeným výběrem stylu](../../../en/images/template-tips/switching-templates/03-switch-templates-styles-edit-menu-style.png)

Vraťte se na svůj web a vyberte změněnou položku nabídky, abyste
ověřili, že se zobrazuje s vybraným stylem šablony.

*Přeložil openai.com*