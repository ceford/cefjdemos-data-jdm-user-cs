<!--
{
    "source": "https://docs.joomla.org/Article_Images_and_Links",
    "title": "\u010cl\u00e1nek: \u00dapravy \u2013 Obr\u00e1zky a odkazy",
    "description": " ",
    "author": ""
}
-->

## Úvod

V jiných článcích bylo popsáno, jak vložit obrázky a odkazy do obsahu
článku. Tento článek popisuje použití karty *Obrázky a odkazy*
k přidání dvou typů obrázků a až tří odkazů, které se používají ve
standardizovaných rozvrženích. Stručně:

- *Úvodní obrázek* se používá v rozvrženích Kategorie – blog nebo seznam jako
  dodatečná vizuální ukázka typu očekávaného obsahu.
- *Obrázek celého článku* je umístěn v horní části celého článku jako vizuální
  úvod do obsahu.
- Odkazy: Odkaz A, Odkaz B a Odkaz C jsou umístěny nad textem článku.

## Snímek obrazovky

Pro tento článek, jehož výchozím obrázkem byl zelený rosniček široký
1024 pixelů, byly vytvořeny dva menší obrázky o šířce 128 a 256 pixelů.
Poznámka: obrázky je nejlepší připravit ve vašem oblíbeném nástroji pro
zpracování obrázků, například v programu *Gimp*. Malý a středně velký obrázek
byly použity k vytvoření následujících snímků obrazovky.

![Formulář úprav článku, karta obrázků a odkazů](../../../cs/images/articles/article-images-and-links/01-articles-edit-images-and-links-tab.png)

## Pole formuláře

### Úvodní obrázek

- **Úvodní obrázek** Vyberte vhodný obrázek, který se použije v rozvrženích blogu,
  kde se obvykle zobrazí nad názvem článku. Toto pole je volitelné. Pokud zůstane
  prázdné, v rozvržení blogu nebude žádný úvodní obrázek.
- **Popis obrázku (alternativní text)** Zadejte vhodný popis obrázku pro
  čtečky obrazovky.
- **Dekorativní obrázek** Pokud není zadán žádný *Popis obrázku* a toto tlačítko
  není zaškrtnuto, stránka neprojde testy přístupnosti. Pokud je toto tlačítko
  zaškrtnuto, vloží se prázdný atribut `alt`. To může stránce umožnit projít
  testy přístupnosti. Pravděpodobně je nejlepší vždy použít dobrý stručný
  popis obrázku.
- **Třída obrázku** Výchozí třída je *left*, což znamená obtékání zleva. Jakákoli
  jiná hodnota obtékání zde však nebude mít žádný účinek, protože ji nelze
  použít u položek mřížky nebo flexboxu.
- **Titulek obrázku** Slova zadaná zde se zobrazí jako titulek pod obrázkem.
  **Varování:** Nepoužívejte přesně stejná slova pro alternativní text i text
  titulku. Čtečky obrazovky tuto informaci oznámí dvakrát.
    - Alternativní text by měl poskytovat stručný popis toho, co se na obrázku nachází.
    - Titulek by měl obvykle poskytovat kontext, který obrázek propojí s okolním
      obsahem, nebo upozorní na určitou informaci.

### Obrázek celého článku

Stejná pole jako u úvodního obrázku, ale obrázek se používá v jiném kontextu.
Viz snímky obrazovky webu níže.

### Odkaz A

- **Odkaz A** URL prvního odkazu, který se zobrazí na pevném místě v textu
  článku. Může jít o úplnou URL externího webu nebo o odkaz na stránku na
  stejném webu.
- **Text odkazu A** Zadejte text, který se použije pro cílový odkaz.
- **Cílové okno URL** Vyberte jednu z možností cíle:
  - **Použít globální nastavení (otevřít v nadřazeném okně)**
  - **Otevřít v nadřazeném okně** Toto je preferované chování, protože
    k návratu na předchozí stránku lze použít tlačítko prohlížeče *Zpět*.
  - **Otevřít v novém okně** Někteří uživatelé to preferují, ale pro uživatele
    mobilních zařízení je to matoucí, protože není zřejmé, že bylo otevřeno nové
    okno, a není k dispozici tlačítko *Zpět*.
  - **Otevřít ve vyskakovacím okně** Zobrazí se malé vyskakovací okno. Hlavní
    okno zůstane k dispozici. Každé kliknutí na odkaz otevře další instanci
    vyskakovacího okna.
  - **Modální okno** Otevře odkaz v modálním vyskakovacím okně. Od Joomly 6
    může odkaz vést na externí zdroj nebo na skrytý text v aktuálním článku.
    V níže uvedeném příkladu by místní cíl odkazu byl *#my-popup-target* a text
    odkazu libovolný vhodný:
    ```html
    <div class="hidden">
        <div id="my-popup-target">
            <p class="p-3">Lorem ipsum dolor sit amet, cu vis velit signiferumque, eos no possim mollis facilisi.</p>
        </div>
    </div>
    ```

### Odkazy B a C

Zadávání údajů je úplně stejné jako u odkazu A.

## Snímky obrazovky webu

Snímek obrazovky níže zobrazuje rozvržení kategorie typu blog s *Úvodním
obrázkem*. Možná by bylo lepší použít panoramatický obrázek se stejnou výškou,
ale mnohem větší šířkou, aby se využil prázdný bílý prostor.

![Příklad úvodního obrázku na stránce kategorie typu blog](../../../cs/images/articles/article-images-and-links/02-site-intro-image.png)

Snímek obrazovky níže zobrazuje stránku samostatného článku s *Obrázkem celého
článku* a *Odkazem A*. Obrázek byl zarovnán doprava a viditelný titulek uvádí
něco, co doplňuje popis, aby dával smysl uživatelům čteček obrazovky.

![Příklad obrázku celého článku na stránce samostatného článku](../../../cs/images/articles/article-images-and-links/03-site-full-article-image.png)

*Přeložil openai.com*

