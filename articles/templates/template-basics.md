<!--
{
    "source": "https://docs.joomla.org/J4.x:Template_Basics",
    "title": "Z\u00e1klady \u0161ablon",
    "description": " ",
    "author": ""
}
-->

## Úvod

V Joomla! je šablona kolekce souborů, které společně definují vzhled
webu. Joomla 4 poskytuje dvě šablony: Atum je šablona administrace
používaná pro správu webu a Cassiopeia je šablona webu používaná
návštěvníky. Od nezávislých dodavatelů je k dispozici mnoho dalších
šablon webu, a to buď zdarma, nebo za mírný poplatek. Ve skutečnosti
existuje celý průmysl založený na poskytování specializovaných šablon
webů.

Typická šablona webu obsahuje soubory PHP pro rozvržení obsahu a
soubory CSS pro nastavení stylu obsahu. Často obsahuje také další
soubory, například obrázky používané v rozvržení a soubory JavaScriptu
používané k interakci s funkcemi webu, jako jsou odkazy a tlačítka.
Následující snímek obrazovky zobrazuje složky a soubory šablony
Cassiopeia v nové instalaci Joomla 4:

![přizpůsobení šablon – stránka Cassiopeia](../../../en/images/templates/template-basics/01-templates-customise-cassiopeia.png)

Všimněte si, že soubory PHP jsou ve složce webu /templates a mediální
soubory jsou ve složce webu /media.

## Pozice šablony

Šablona webu definuje pozice hlavního obsahu, například jednotlivého
článku nebo rozvržení blogu doporučených článků, a také všech modulů,
které se mají zobrazit nad hlavním obsahem, pod ním, vlevo nebo vpravo.
Následující ilustrace zobrazuje pozice dostupné v šabloně Cassiopeia:

![diagram pozic šablony](../../../en/images/templates/template-basics/02-cassiopeia-template-positions.png)

Pozice šablony si také můžete zobrazit v libovolné šabloně nastavením
možnosti Náhled pozic modulů na hodnotu Povolit ve formuláři
Šablona: Možnosti a následným přidáním ?tp=1 k adrese URL. Pokud je
k adrese URL již připojen řetězec dotazu, přidejte místo toho &tp=1.

## Uživatelské styly

Cassiopeia nabízí některé možnosti, které můžete změnit a upravit tak
vzhled webu (existuje samostatný článek o přizpůsobení šablony
Cassiopeia). To však nemusí pro vaše účely stačit. Vlastní změny
vzhledu můžete provést pomocí šablony stylů user.css. Tu musíte vytvořit
sami ve formuláři Šablony: Přizpůsobit. Stačí vybrat Nový soubor a zadat
Název souboru: user, vybrat Typ souboru: .css a ze seznamu složek
vybrat css. Poté ve formuláři Upravit vyberte nově vytvořený soubor
user.css a zadejte některé styly, například pro nastavení tmavě zelené
barvy nadpisů:
```css
    h1, h2, h3, h4, h5, h6 {
      color: darkgreen;
    }
```

## Přepsání šablony

Kromě celkového rozvržení definovaného šablonou webu má každá komponenta
nebo modul šablonu, která definuje její vzhled v rámci celkového
rozvržení. Takové šablony se nacházejí ve složce tmpl uvnitř komponenty
nebo modulu. Některé pluginy mají také šablony. Existují také rozvržení,
která lze volat z libovolného typu rozšíření.

Někdy vám některá z těchto šablon *rozšíření* nemusí zcela vyhovovat.
V takovém případě můžete vytvořit přepsání šablony. Jedná se o kopii
kódu použitého k vytvoření rozvržení rozšíření, kterou můžete upravit
podle svých potřeb. Následující snímek obrazovky zobrazuje formulář
Šablona: Přizpůsobit – Vytvořit přepsání:

![přepsání šablony](../../../en/images/templates/template-basics/03-cassiopeia-customisation-create-overrides.png)

Cassiopeia již obsahuje některá přepsání. To může působit problémy.
Pokud změníte některé z výchozích souborů Cassiopeia, budou vaše změny
při další aktualizaci Joomla přepsány (a tedy ztraceny). Řešením jsou
odvozené šablony.

## Alternativní rozvržení

Šablona nebo přepsání šablony definuje vzhled rozšíření v konkrétním
souboru, například default.php. V některých případech můžete chtít
volit mezi výchozím a alternativním rozvržením. Nabídka v horní pozici
například obvykle vyžaduje jiné rozvržení než stejná nabídka v postranní
pozici. V modulu nabídky je na kartě Pokročilé ve formuláři úprav modulu
parametr Rozvržení, který umožňuje vybrat z dostupných alternativních
rozvržení. Existuje samostatný návod o alternativních rozvrženích
šablon.

## Odvozené šablony

Odvozená šablona používá soubory své nadřazené šablony s výjimkou
souborů, které se nacházejí v odvozené šabloně. Můžete mít například
v nadřazené a odvozené šabloně různé soubory user.css, aby různé stránky
mohly používat různá barevná schémata. Nebo můžete zkopírovat soubor
index.php z nadřazené šablony do odvozené šablony a upravit jej tak,
aby odvozená šablona vytvářela jiné rozvržení než nadřazená šablona.
Existuje samostatný návod o odvozených šablonách.

*Přeloženo pomocí openai.com*