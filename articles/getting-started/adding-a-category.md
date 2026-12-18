<!--
{
    "source": "https://docs.joomla.org/J4.x:Getting_Started:_Adding_a_Category",
    "title": "P\u0159id\u00e1n\u00ed kategorie",
    "description": " ",
    "author": ""
}
-->

## Úvod

Vlastníci webových stránek s více než hrstkou článků by měli přemýšlet o tom,
jak nejlépe prezentovat obsah pro snadnou navigaci. Pokud například máte
zoo, muzeum, sbírku minerálů nebo jen velkou zahradu, můžete mít třeba 1000
exemplářů, které je třeba popsat. Jeden článek pro každý exemplář, s
fotografiemi, vyžaduje určitou organizační strukturu. Kdyby články byly
soubory, pravděpodobně byste je umístili do hierarchie souborů. V redakčním
systému články nejsou soubory, ale kategorie poskytují podobnou stromovou
strukturu. Příklad:

| Kategorie   | Podkategorie                            |
|------------|-----------------------------------------|
| Savci      | Lidoopi, Opice, Kopytníci, Psi, Kočky   |
| Plazi      | Hadi, Ještěři, Krokodýli, Želvy         |
| Obojživelníci | Žáby, Ropuchy                         |
| Ptáci      | Dravci, Kachny, Rackové, Pěnkavy, Sýkory |
| Členovci   | Pavouci, Motýli, Včely, Kobylky         |
| Ryby       | Žraloci, Lososi, Tresky, Sleď, Makrely  |

Podkategorie mohou mít také další podkategorie. Zdá se, že maximální
zvládnutelná hloubka je přibližně sedm úrovní. Pro výše uvedenou tabulku by
muzeum mohlo přidat další nadřazené kategorie:

```text
nature -> life -> animals -> mammals...
nature -> life -> plants -> trees...
nature -> minerals...
history -> egypt...
science -> astronomy...
science -> chemistry...
```

Představte si, kolik exemplářů uchovává národní nebo malé městské muzeum!

## Typy položek nabídky

Existuje několik typů položek nabídky navržených pro práci s kategoriemi:

- **Blog kategorie** Toto je rozvržení stránky, které obsahuje jeden nebo dva
  úvodní náhledy článků, často přes celou šířku stránky, poté několik dalších
  náhledů článků ve dvou nebo třech sloupcích a nakonec stránkování pro
  přechod na další články ve stejné kategorii. Náhled tvoří obsah před
  zalomením stránky, často první jeden nebo dva odstavce. Domovská stránka
  *Úvod* je často blog kategorie, který zahrnuje *Všechny kategorie*. Rozvržení
  *Doporučené články* je podobné blogu kategorie a často se také používá jako
  domovská stránka.
- **Seznam kategorie** Toto rozvržení seznamu zobrazuje seznam článků
  v kategorii. Lze je zobrazit s filtrem Vyhledávání, který umožňuje
  vyhledávat články podle názvu, autora, počtu zobrazení, štítků nebo měsíce
  vydání.
- **Seznam všech kategorií ve stromu kategorií článků** Toto rozvržení uvádí
  strom kategorií začínající zvolenou nadřazenou kategorií. Každou větev lze
  sbalit a rozbalit a toto rozvržení je nejužitečnější pro rozsáhlé a složité
  stromové struktury kategorií.

Položkám nabídky se věnuje pozdější článek.

## Vytvoření kategorie

Následující příklad používá kategorii Savci inspirovanou výše uvedeným seznamem
k demonstraci vytvoření nové kategorie:

![Formulář úpravy kategorie](../../../cs/images/getting-started/adding-a-category/01-article-category-edit.png)

- V nabídce administrátora vyberte položku **Obsah** a rozbalte ji.
- Kliknutím na ikonu **+** vedle položky nabídky *Kategorie* otevřete
  formulář úprav kategorie.
- Formulář **Články: Nová kategorie** obsahuje pouze jedno povinné pole:
  *Název*, v tomto případě *Savci*.
- Pole **Popis** je volitelné, ale je nejlepší je vyplnit, protože se používá
  v některých seznamech. Návrh:<br>
  *Savci jsou teplokrevní živočichové, kteří rodí živá mláďata.*
- Pole **Nadřazená položka** určuje, zda jde o primární kategorii
  (-Bez nadřazené položky-) nebo podkategorii vybranou ze seznamu kategorií.
- Kliknutím na **Uložit a zavřít** se vrátíte na stránku seznamu
  **Články: Kategorie**.

Tato kategorie je nyní k dispozici pro použití s články.

*Přeložil openai.com*