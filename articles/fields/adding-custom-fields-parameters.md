<!--
{
    "source": "https://docs.joomla.org/J3.x:Adding_custom_fields",
    "title": "Parametry pole",
    "description": " ",
    "author": ""
}
-->

## Formulář pro zadávání dat pole

V seznamu výběru Typ ve formuláři pro zadávání dat pole je k dispozici 16 nebo více typů polí. Většina polí formuláře je pro všechny typy polí stejná, ale některá se mění podle vybraného typu. Tento článek popisuje společné parametry všech polí. Formulář pro zadávání dat je také stejný pro pole **Článek**, **Kontakt** a **Uživatel** a jejich pole kategorií.

Seznam polí bude zpočátku prázdný. Chcete-li začít například s poli článku:
* Na panelu nástrojů v seznamu Články: Pole vyberte **Nový**.

Formulář se skládá z pole Nadpis a čtyř karet.

![Obecná karta parametrů pole](../../../cs/images/fields/adding-custom-fields-parameters/01-fields-parameters-general-tab.png)

## Nadpis

Nadpis se zobrazuje na stránce seznamu *Články: Pole*, kde jej lze vybrat a otevřít pole pro úpravy. Nadpis se nezobrazuje při vytváření článku ani ve frontendu. Z nadpisu však může být vytvořen štítek, který se zobrazuje ve formuláři pro zadávání dat článku a může se zobrazovat ve zobrazení článku.

### Karta Obecné

#### V levém panelu:

- **Typ** Vyberte jeden ze 16 typů polí z rozevíracího seznamu. Po uložení pole je tento typ trvalý. Později jej nelze změnit.
- **Název** Název se použije k identifikaci pole. Ponechte toto pole prázdné a Joomla vyplní výchozí hodnotu z nadpisu.
- **Štítek** Použijte popisný štítek pro pole. Tento text se nepřekládá. Pokud pro štítek nezadáte žádný text, použije se jako text štítku text nadpisu.
- **Popis** Text, který se zobrazí jako nápověda popisující účel pole během zadávání dat. Tento text se nepřekládá a nebude se zobrazovat ve frontendu.
- **Povinné** Nastavte na *Ano*, pokud se jedná o povinné pole, které musí být vyplněno před odesláním článku.
- **Použít pouze v podformuláři** Vysvětlení je nutné [ToDo]
- **Výchozí hodnota** V případě potřeby nastavte výchozí hodnotu. Tento text se nepřekládá.
- **Filtr** Z rozevíracího seznamu vyberte jednu z dostupných možností. Pole bude ověřeno z hlediska souladu s vybraným datovým typem.
- **Maximální délka** Nastavením této hodnoty omezíte délku textových dat, která lze zadat.

### V pravém panelu:

- **Stav** Nastavte stav publikování výběrem z možností *Publikováno*, *Nepublikováno*, *Archivováno* nebo *V koši*.
  - Publikováno: Pole je viditelné při úpravách článku nebo kontaktu. Je také viditelné ve frontendu.
  - Nepublikováno: Pole nebude uživatelům viditelné při úpravách článku nebo kontaktu.
  - Archivováno: Pole se již nebude zobrazovat při úpravách článku nebo kontaktu. Když nastavíte filtr na archivovaná pole, můžete je otevřít ve správci polí.
  - V koši: Pole je odstraněno, ale stále se nachází v databázi. Pomocí funkce Vyprázdnit koš ve Správci polí je lze trvale odstranit z databáze.
- **Skupina polí** Vyberte možnost Žádná nebo skupinu z předdefinovaného seznamu. Skupiny se ve formuláři pro zadávání dat článku zobrazují jako samostatné karty.
- **Kategorie** Pole můžete přiřadit jedné nebo více kategoriím polí. Upozorňujeme, že výchozí možnost *Vše* nezahrnuje články *bez kategorie*.
- **Přístup** Úroveň přístupu pro zobrazení tohoto pole.
- **Jazyk** Vyberte jazyk tohoto vlastního pole. Pokud nepoužíváte vícejazyčnou funkci Joomly, ponechte výchozí možnost *Vše*.
- **Poznámka** Volitelné pole pro vaše osobní poznámky k poli.

### Karta Možnosti

![Obecná karta parametrů pole](../../../cs/images/fields/adding-custom-fields-parameters/02-fields-parameters-options-tab.png)

#### Možnosti formuláře

- **Zástupný text** Zástupný text, který se zobrazí uvnitř vlastního pole
jako nápověda pro zadávání. Zástupný text je aktivní v backendu při
vytváření článku. Ve frontendu jej neuvidíte.
- **Třída pole** Atributy třídy pole při jeho vykreslení. Pokud jsou potřeba
různé třídy, uveďte je oddělené mezerami.
- **Třída popisku (formulář)** Atributy třídy pole v editačním formuláři. Pokud
jsou potřeba různé třídy, uveďte je oddělené mezerami.
- **Upravitelný v** V které části webu se má pole zobrazit: na webu,
v administraci nebo v obou částech.
- **Atribut Showon** Podmíněně zobrazí nebo skryje pole v závislosti na
hodnotě jiných polí. Syntaxe, kterou zde lze použít, je například:
  - `list-of-items:value1[OR]list-of-items:value2`, kde
  - list-of-items: Název již vytvořeného pole, na kterém toto pole
závisí.
  - value1: Hodnota požadovaná v poli se seznamem položek, aby se toto pole zobrazilo.
  - [OR] Vytvoření volby mezi více poli. V tomto příkladu se toto pole
zobrazí, pokud má pole se seznamem položek hodnotu value1 NEBO value2.
  - [AND] Kombinace více polí. Toto pole se zobrazí pouze tehdy, když
pole se seznamem položek mají hodnotu value1 A value2.
  - Můžete také použít hodnotu „neodpovídá“, například list-of-items!:value1. Tato
syntaxe zobrazí toto pole pouze tehdy, když list-of-items neodpovídá hodnotě value1.
  - Chcete-li toto pole zobrazit, když bylo pole list-of-items vybráno a nemá
prázdnou hodnotu, použijte syntaxi list-of-items!: (bez zadání hodnoty).
  - Poznámka: Pole podformuláře zpracovávají název list-of-items odlišně.
Pokud vytvoříte pole podformuláře a přidáte tuto podmínku pro pole,
které v něm vytváříte, musíte místo list-of-items použít field[ID],
kde ID je ID pole list-of-items. Atribut showon pro toto vytvářené podmíněné pole tedy musí být:
field36:value1[OR]field36:value2, kde 36 je ID pole „Seznam položek“.
To vyžaduje upřesnění!

#### Možnosti zobrazení

- **Třída zobrazení** Třída kontejneru pole ve výstupu.
- **Třída hodnoty** Třída hodnoty pole ve výstupu.
- **Popisek** Zobrazit nebo skrýt popisek.
- **Třída popisku (výstup)** Třída popisku ve výstupu, pokud je popisek zobrazen.
- **Automatické zobrazení** Joomla nabízí některé události obsahu, které se spouštějí
během procesu vytváření obsahu. Zde lze definovat, jak mají být vlastní pole
integrována do obsahu. Můžete zvolit *Po nadpisu*,
*Před zobrazením obsahu*, *Po zobrazení obsahu* nebo *Nezobrazovat
automaticky*.
- **Předpona** Pevný text, který se zobrazí před polem, například £.
- **Přípona** Pevný text, který se zobrazí za polem, například EUR.
- **Rozvržení** Vyberte rozvržení z dostupných šablon a přepsání.
- **Zobrazit při režimu pouze pro čtení** Vyberte *Převzít*,
*Ano* nebo *Ne*. Pokud je pole pouze pro čtení (uživatel například nemá
požadovanou úroveň přístupu), má se pole zobrazit, nebo skrýt.

#### Chytré vyhledávání

- **Index vyhledávání** Vyberte ze seznamu možností. Varování: Pokud je vybrána
možnost *Povolit vyhledávání*, obsah pole se indexuje s oprávněními k zobrazení
položky obsahu. To může vést k neočekávanému odhalení informací.

### Karta Publikování

![Obecná karta parametrů pole](../../../cs/images/fields/adding-custom-fields-parameters/03-fields-parameters-publishing-tab.png)

### Karta Oprávnění

Oprávnění pro jednotlivé skupiny uživatelů jsou u akcí *Smazat*, *Upravit*
a *Upravit stav* srozumitelná sama o sobě. Oprávnění určují, kdo může s polem
jako celkem co dělat, například je smazat, změnit nebo zrušit jeho publikování.

![Obecná karta parametrů pole](../../../cs/images/fields/adding-custom-fields-parameters/04-fields-parameters-permissions-tab.png)

Možnost *Upravit hodnotu vlastního pole* může být matoucí. Určuje, kdo může
měnit obsah pole. Ve výchozím nastavení je pro všechny skupiny kromě
superuživatelů nastavena na **Nepovoleno (zděděno)**. Dva příklady:

- **Vlastní registrační údaje uživatele** Předpokládejme, že vytvoříte uživatelské pole
*Pohlaví*, které přidáte do registračního formuláře uživatele. Může jít o seznam
nebo přepínač, který uživateli umožní vybrat muže nebo ženu. V tomto případě
je třeba nastavit oprávnění pro skupinu Veřejnost na *Povoleno*. Jinak nebude
mít hostující uživatel možnost vybrat pohlaví. Protože všechny ostatní skupiny
dědí oprávnění ze skupiny Veřejnost, registrovaný uživatel bude moci po
přihlášení změnit volbu pohlaví ve svém profilu.
- **Komentář k článku** Předpokládejme, že chcete autorovi umožnit přidat
komentář k článku. Může jít o textové pole s omezenou délkou. V tomto případě
je třeba nastavit oprávnění pro skupinu Autor na *Povoleno*. Skupiny Editor
a Vydavatel toto nastavení převezmou při uložení formuláře. Skupiny Správce
a Administrátor mají oprávnění upravovat články, ale ne hodnoty vlastních polí,
pokud není také hodnota pro skupinu Správce nastavena na *Povoleno*.

*Přeložil openai.com*