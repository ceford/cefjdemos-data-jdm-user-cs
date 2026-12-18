<!--
{
    "source": "https://docs.joomla.org/Adding_an_image_to_an_article",
    "title": "\u010cl\u00e1nek: \u00dapravy \u2013 obr\u00e1zky",
    "description": " ",
    "author": ""
}
-->

## Úvod

Je důležité si uvědomit, že obrázky pro webové dokumenty jsou ukládány
odděleně od textu HTML. Když je vyžádána webová stránka, prohlížeč nejprve
načte text a samostatné podpůrné soubory, jako jsou šablony stylů a
skripty JavaScriptu. Obrázky se načítají později. Prohlížeč a webový server
často vyjednávají, kterou verzi obrázku načíst tak, aby odpovídala velikosti
a rozlišení obrazovky prohlížeče. Dokonce je k dispozici rozšíření Joomla,
které vytváří několik verzí zdrojového obrázku v různých velikostech a
formátech, aby se zlepšila rychlost doručování a vykreslování.

Obrázky se do webových stránek vkládají zahrnutím vhodně naformátovaných
odkazů. Existují dva různé mechanismy pro vkládání obrázků do článků:

- Karta *Obsah* editačního formuláře umožňuje vložit jeden nebo více odkazů na obrázky
  přímo do textu článku. To je předmětem tohoto článku.
- Karta *Obrázky a odkazy* editačního formuláře umožňuje vložit obrázek jako
  *Úvodní obrázek* nebo *Obrázek celého článku*, případně obojí. Tomu se věnuje
  samostatný článek o [obrázcích a odkazech](jdocmanual?article=user/articles/article-images-and-links).

Je užitečné rozlišovat mezi místními a vzdálenými obrázky:

- **Místní obrázky** se nacházejí na stejném webu jako instalace Joomla,
  obvykle ve složce *images*. Odkazy na obrázky nemusí obsahovat protokol
  ani název domény, protože ty jsou převzaty z nastavení webu.
- **Vzdálené obrázky** se nacházejí někde jinde na internetu. Odkaz na ně musí
  obsahovat protokol a název domény. Používání vzdálených obrázků pomocí
  takzvaného *hot-linkingu* může být dnes povoleno, ale zítra už ne. Používání
  vzdálených obrázků bez svolení je považováno za nevhodné chování, nebo dokonce krádež.

## Přidání místního obrázku

Nejlepším způsobem vložení místních obrázků je použití tlačítka **Obsah CMS → Média** 
na editačním panelu TinyMCE. Otevře dialog Média, který umožňuje 
vybrat libovolný obrázek ze složky s obrázky webu.

**Důležité:** Nejprve umístěte kurzor na místo, kde se má obrázek zobrazit.
Může to být na začátku nebo na konci odstavce nebo v prázdném odstavci.

![Dialogové okno médií](../../../cs/images/articles/article-images/01-articles-edit-images-media.png)

V dialogovém okně přejděte k obrázku, který chcete použít, a vyberte jej. Po 
výběru se zobrazí formulář s výzvou k zadání dalších údajů.

- **Popis obrázku (alternativní text)** Je důležitý z hlediska přístupnosti
  a dodržování webových standardů.
- **Třída obrázku** Pokud je obrázek použit bez popisku, lze zde použít některé
  vlastní třídy. Například *float-end ms-2 mb-1* zarovná obrázek doprava
  a obtéká jej textem s okraji vlevo a dole, aby se text obrázku nedotýkal.
- **Třída obrázku Figure** Pokud je nastaven popisek, lze na prvek Figure
  použít případnou třídu pro zarovnání.  Všimněte si, že v šabloně Cassiopeia
  jsou okraje prvku Figure nastaveny šablonou stylů, takže postačí třída
  *float-start* nebo *float-end*.
- **Popisek obrázku Figure** Povolí popisek, který zobrazí obsah tohoto
  pole jako popisek pod obrázkem.

**Důležité:** Pokud je pole *Popisek obrázku Figure* prázdné, obrázek bude vložen
do značky `<img...>` a pole *Třída obrázku Figure* nebude použito. Pokud
pole *Popisek obrázku Figure* obsahuje text, značka `<img...>` bude obalena
značkami `<figure>...</figure>`. Nejužitečnější třídy, které lze přidat, jsou
*float-start* a *float-end*, které umístí obrázek vlevo nebo vpravo na stránce
a umožní obtékání textem.

Výběrem tlačítka *Vložit médium* obrázek vložíte. Obrazovka Vložit obrázek
se zavře a obrázek se zobrazí v editoru. Případně můžete vybrat tlačítko
*Zrušit* a obrazovku Vložit obrázek opustit.

**Tip:** Výběrem tlačítka Přepnout editor zobrazíte použité styly obrázku
a prvku Figure. Pro přesunutí prvku Figure nebo img může být nutné jej vyjmout
a vložit.

### Použití přetažení místních obrázků

Obrázek můžete přetáhnout z plochy nebo prohlížeče souborů přímo do 
textu článku a obrázek se nahraje do složky médií a vloží do článku. Jediným 
háčkem je, že všechny takto nahrané obrázky budou umístěny ve stejné složce médií. 

Umístění *Adresáře obrázků* používaného pro nahrávání a povolení této funkce
(ve výchozím nastavení je zapnutá) se nastavuje v možnostech konfigurace TinyMCE.

## Přidání odkazu na vzdálený obrázek

Pokud se obrázek, který chcete použít, nenachází ve složce images vaší instalace
Joomla, je nutné použít poněkud odlišný postup.

- Výběrem **Vložit → Obrázek** na panelu TinyMCE otevřete dialogové okno.
- Do pole **Zdroj** vložte URL obrázku.
- Podle potřeby vyplňte ostatní pole.
- Karta **Pokročilé** poskytuje některé možnosti formátování použité jako vložené
  styly. Experimentujte s hodnotami 1rem, 2, groove.

![Dialogové okno pro vložení obrázku](../../../cs/images/articles/article-images/02-articles-edit-images-external-image.png)

### Použití přetažení k vložení odkazů na vzdálené obrázky

Odkaz na obrázek z webu můžete přímo přetáhnout do textu článku.
Mějte však na paměti, že se tím může zkopírovat také HTML kontejneru obrázku
s deklaracemi tříd, které nejsou pro váš web platné.

## Nahrávání obrázků pomocí dialogu Média

Nové obrázky můžete nahrát do složky s obrázky ze stránky
*CMS Content -> Media*.

- Otevřete dialog Média a přejděte do složky, kam chcete
  ukládat nové obrázky pro aktuální článek.
- Výběrem tlačítka Upload vlevo nahoře na obrazovce Média otevřete
  prohlížeč souborů.
- Vyberte soubory obrázků, které chcete nahrát. Výběr potvrďte volbou Open
  v prohlížeči souborů. Poznámka: Styl a rozložení prohlížeče souborů závisí
  na používaném prohlížeči a operačním systému.
- Vybrané soubory se na obrazovce Média/Obrázek zobrazí v abecedním pořadí.
- Po dokončení nahrávání se v horní části obrazovky zobrazí zelené
  potvrzení.

Nyní můžete nahraný obrázek vybrat a vložit stejně jako dříve.

*Přeložil openai.com*