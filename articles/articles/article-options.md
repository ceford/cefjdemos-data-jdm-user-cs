<!--
{
    "source": "https://docs.joomla.org/J6.x:_Article_Options",
    "title": "\u010cl\u00e1nek: \u00daprava \u2013 Mo\u017enosti",
    "description": " ",
    "author": ""
}
-->

## Úvod

Slovo *Možnosti* je v Joomla! nejednoznačné. Někdy je zaměnitelné
se slovem *Parametry* a většina seznamových zobrazení komponent má na
panelu nástrojů tlačítko *Možnosti*. To vede na stránku Možnosti, kde se
nastavují parametry pro komponentu jako celek. Kromě toho má mnoho
formulářů pro úpravu položek komponent k dispozici kartu s názvem
*Možnosti*, která slouží k nastavení parametrů pro danou jednotlivou položku.

Tento článek se zabývá kartou *Možnosti* ve formuláři *Článek: Úprava*. Na
tomto místě se nastavují parametry ovlivňující celkový vzhled upravovaného
článku. Možnostem pro články jako celek se věnuje samostatný článek.

## Snímek obrazovky

Karta *Možnosti* ve formuláři *Článek: Úprava* obsahuje řadu panelů, ve
kterých lze většinou zvolit *Použít globální nastavení (Skrýt nebo
Zobrazit)*, *Skrýt* nebo *Zobrazit*. Následující částečný snímek obrazovky
ukazuje obecné rozvržení.

![Karta možností úpravy článku](../../../cs/images/articles/article-options/01-articles-edit-options-tab.png)

## Panel Rozvržení

Článek nebo jeho část se může zobrazit jako samostatná stránka nebo v rozvržení
blogu kategorie řízeném položkou nabídky. Položka nabídky blogu obsahuje
u většiny polí rozvržení možnosti *Použít globální nastavení*, *Ano/Ne* nebo
*Zobrazit/Skrýt* a *Použít nastavení článku*. Možnosti v tomto panelu nemají
v rozvržení blogu žádný účinek, pokud není v položce nabídky vybrána možnost
*Použít nastavení článku*.

V opačném případě tyto možnosti ovlivňují vzhled upravovaného článku
v samostatném zobrazení.

- **Rozvržení** Ve výchozí instalaci jsou nabídnuty první dvě možnosti:
  - **---Z globálních možností--- / Použít globální nastavení** Tato možnost odkazuje na nastavení *Články: Možnosti*, které je dostupné pomocí tlačítka *Možnosti* na panelu nástrojů v seznamovém zobrazení *Články*. Její hodnota *Vybrat rozvržení* je nastavena na *Výchozí*.
  - **---Z komponenty--- / Výchozí** Tato možnost odkazuje na nastavení v *Články: Možnosti*. Ve výchozí instalaci je v podstatě stejná jako možnost *Použít globální nastavení*. Pokud však existuje přepsání s názvem default.php, použije se pro rozvržení toto přepsání.
  - **---Ze šablony cassiopeia--- / název přepsání** Pokud bylo vytvořeno přepsání šablony s jiným názvem než *default*, zobrazí se zde a lze je vybrat jako alternativní rozvržení.
- **Název** Obvykle se název článku zobrazuje, ale mohou nastat okolnosti,
  kdy to není vhodné. Výběrem možnosti *Skrýt* název článku ve zobrazení
  stránky vynecháte.
- **Propojené názvy** Výchozím chováním je vytvořit z názvu článku odkaz na
  článek, kde se zobrazuje v rozvržení blogu nebo seznamu. Toto nastavení je
  řízeno položkou nabídky. Lze nastavit *Použít globální nastavení (Ano)*,
  *Použít nastavení článku*, *Ne* nebo *Ano*. Pokud je položka nabídky
  nastavena na *Použít nastavení článku*, použije se hodnota *Propojené názvy*
  v článku. V opačném případě nemá toto nastavení žádný účinek. Pokud název
  není propojený, můžete k přístupu k článku z rozvržení blogu nebo seznamu
  použít odkaz *Číst dále*.
- **Štítky** Zobrazit nebo skrýt štítky na stránce samostatného článku.
- **Úvodní text** Zobrazit nebo skrýt úvodní text na stránce samostatného článku.
  V některých případech můžete chtít mít pro rozvržení blogu zcela odlišný
  úvodní text, který se v úplném textu článku vynechá.
- **Pozice informací o článku** Týká se bloku informací o článku s nadpisem
  *Podrobnosti*, který obsahuje informace *Autor*, *Kategorie*, *Publikováno*
  a *Návštěvy*. Ve výchozím nastavení se tento blok zobrazuje nad textem
  článku. Nastavením na možnost Dole jej v zobrazení samostatného článku
  přesunete pod text článku. Pokud je nastavena možnost *Rozdělit*, položka
  *Návštěvy* se přesune pod text článku.
- **Název informací o článku** Zobrazit nebo skrýt slovo *Podrobnosti* nad
  seznamem informací o článku v zobrazení samostatného článku.

## Panel Kategorie

Pole v tomto panelu fungují podle očekávání. V zobrazeních blogu mají přednost
nastavení položky nabídky, pokud není nastavena na *Použít nastavení článku*.

- **Kategorie** Zobrazit nebo skrýt název kategorie.
- **Propojit kategorii** Propojit (Ano nebo Ne) název kategorie. Pokud je
  nastaveno na *Ano*, název kategorie odkazuje na její blog.
- **Nadřazená kategorie** Pokud je nastaveno na Ano, zobrazí se nadřazená
  kategorie jako samostatná položka nad kategorií v informacích o článku
  *Podrobnosti* v rozvržení samostatného článku.
- **Propojit nadřazenou kategorii** Pokud je nastaveno na Ano, název nadřazené
  kategorie odkazuje na stránku jejího blogu.

## Panel Asociace

Tento panel je k dispozici pouze na vícejazyčných webech.

- **Asociace** Pokud je nastaveno na Zobrazit, přidá se do informací o článku
  další položka začínající textem *K dispozici také:* následovaným vlajkami
  představujícími verze tohoto článku dostupné v jiných jazycích.
- **Použít vlajky obrázků** Tato položka se zobrazí, pokud je položka
  *Asociace* nastavena na *Zobrazit*. Výchozí hodnota *Ano* zobrazuje tlačítka
  jako vlajky jazyků. Alternativní hodnota *Ne* zobrazuje tlačítka jako kódy
  jazyků, například *en-GB*.

## Panel autora

- **Autor** Zobrazí nebo skryje jméno autora tohoto článku v zobrazení
  samostatného článku. Řádek v informacích o článku zní
  *Napsal: Jméno autora*
- **Odkaz na kontaktní stránku autora** Ano nebo ne pro propojení jména autora
  s kontaktní stránkou autora, pokud existuje.

## Panel data

Články Joomla ukládají několik dat. Pokud jsou zobrazena, každé z následujících
se u samostatného článku zobrazí na samostatném řádku v informacích o článku.
Nezapomeňte, že rozvržení blogu používají nastavení položky nabídky, pokud není
nastavena na *Použít nastavení článku*. Formát data je 03. listopadu 2024, ale
lze jej změnit ...[ToDo]

- **Datum vytvoření** Ve výchozím nastavení skryto.
- **Datum úpravy** Ve výchozím nastavení skryto.
- **Datum publikování** Ve výchozím nastavení zobrazeno.

## Panel možností

- **Navigace** U článku, který je jedním z několika článků v kategorii, se pod
  textem článku zobrazují tlačítka *Předchozí* a *Další*, pomocí kterých lze
  přejít na předchozí nebo následující stránku. Pokud je nastaveno na *Skrýt*,
  navigační tlačítka se na stránkách samostatného článku nezobrazí.
- **Počet zobrazení** Celkový počet zobrazení článku jako samostatného článku,
  zobrazený v seznamu informací o článku.
- **Neautorizované odkazy** Toto nastavení ovlivňuje rozvržení blogu, takže
  příslušná položka nabídky blogu kategorie musí mít hodnotu
  *Možnosti: Neautorizované odkazy* nastavenou na *Ano* nebo
  *Použít nastavení článku*. Pokud je u tohoto článku položka *Přístup*
  nastavena na *Registrovaní* a nastavení v článku není *Ne*, zobrazí se
  *Úvodní text* článku v rozvržení blogu, ale popisek tlačítka Číst dál bude
  *Zaregistrujte se pro další čtení...*. Kliknutí na odkaz Číst dál bude
  vyžadovat přihlášení pro zobrazení úplného obsahu článku.
- **Umístění odkazů** Týká se umístění odkazů na kartě Obrázky a odkazy, Odkaz A,
  B a C. Výchozí umístění je nad textem článku. Tato možnost umožňuje umístit
  odkazy pod text článku nebo je nezobrazovat vůbec.
- **Text Číst dál** Běžný text *Číst dál:* následovaný názvem článku se přebírá
  z hodnot řetězců/klíčů jazyka. Zde lze zadat vlastní úpravu pouze pro tento
  článek, například *Zobrazit celý článek:* následované názvem článku.
- **Název stránky v prohlížeči** Název stránky je obvykle název článku. Pokud
  to není vhodné, lze zde zadat alternativní název stránky pro použití na
  stránce samostatného článku. Zobrazí se na kartě prohlížeče a v oblasti
  `<head>...</head>` stránky. Budou jej používat vyhledávače.
*Přeložil openai.com*