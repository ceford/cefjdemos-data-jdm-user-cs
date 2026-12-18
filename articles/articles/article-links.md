<!--
{
    "source": "https://docs.joomla.org/J4.x:Article_Links",
    "title": "\u010cl\u00e1nek: Upravit \u2013 Odkazy",
    "description": " ",
    "author": ""
}
-->

## Přístupné odkazy

Vyberte odkaz v dokumentu a prohlížeč otevře odkazovaný dokument
buď ve stejném okně, v novém okně nebo na nové kartě. Osoba používající
čtečku obrazovky se může pohybovat pouze pomocí odkazů, takže text odkazu
musí být smysluplný.

Následující příklad představuje **dobrou praxi**, protože uvádí, kam odkaz
vede:

- Další informace najdete v našem [Manifestu](#)

Následující příklad představuje **špatnou praxi**, protože neposkytuje žádné vodítko k
povaze cíle a na stejné stránce může být několik podobných odkazů:

- Další informace získáte kliknutím [zde](#)

Další informace o přístupných odkazech najdete v tomto článku
[Vytváření platných a přístupných odkazů](https://www.a11yproject.com/posts/creating-valid-and-accessible-links/).

## Odkazy vložené do obsahu

Tento článek se zabývá odkazy vloženými do obsahu článku. Samostatný článek
se věnuje použití karty [Obrázky a odkazy](jdocmanual?article=user/articles/article-images-and-links)
pro zahrnutí odkazů souvisejících s článkem.

Odkazy vložené do článku mohou vést na jiné stránky v rámci webu (interní
odkazy) nebo na jiné weby (externí odkazy). Postup vložení těchto dvou
typů se liší. Oba jsou popsány níže.

## Vložení interního odkazu

Postup vložení odkazu na článek na stejném webu je jednoduchý:
- Zadejte větu obsahující text odkazu. Například:
  
  *Další informace najdete na stránce o žábách.*
- Vyberte text odkazu: *Žáby*

Odkaz může vést na samostatný článek nebo na položku nabídky pro blog
kategorie, seznam kategorií nebo doporučené články.

### Odkaz na samostatný článek

- V rozevíracím seznamu *Obsah CMS* vyberte *Článek*.
- V dialogovém okně Článek vyberte požadovaný název článku. 
- Uložte článek a vyzkoušejte jej pomocí tlačítka Náhled na panelu nástrojů.

### Odkaz na položku nabídky

- V rozevíracím seznamu *Obsah CMS* vyberte *Nabídka*.
- V dialogovém okně Nabídka vyberte požadovanou položku nabídky. 
- Uložte článek a vyzkoušejte jej pomocí tlačítka Náhled na panelu nástrojů.

## Vložení externího odkazu

U externího odkazu je nejlepší zkopírovat odkaz z adresního řádku prohlížeče.
Za tímto účelem je užitečné mít otevřená samostatná okna nebo karty pro
formulář webu *Články: Upravit* a vzdálený web, na který odkaz vytváříte.
Postup:

- Najděte nebo vytvořte větu obsahující text, který má být použit jako text odkazu. 
  Například:

  *Další informace najdete v článku Wikipedie o rosničkách.*
- Vyberte slovo nebo slova, na která má odkaz vést, v tomto případě *Rosničky*.
- Poté použijte jednu z následujících metod: 
  - V nabídce Text článku vyberte **Vložit → Odkaz** (první panel nástrojů
    v horní části karty Obsah).
  - Poklepejte na vybraný text a otevřete malou místní nabídku, která obsahuje
    ikonu odkazu, kterou můžete vybrat.

Obě metody otevřou dialogové okno Vložit/Upravit odkaz, které vyplňte
následujícím způsobem:

- Do pole *URL* vložte odkaz zkopírovaný z adresního řádku okna s cílem.
- Pole *Text k zobrazení* by mělo obsahovat text, který jste vybrali
  před otevřením dialogového okna. Pokud ne, bude do článku vložen libovolný text,
  který sem zadáte, proto musí dávat smysl v kontextu. Připomínka: vyhněte se textům
  *Klikněte zde* nebo *Číst více*.
- Pole *Název* vytvoří atribut Title odkazu, ale jeho použití prohlížeči je
  z hlediska přístupnosti nekonzistentní a kontroverzní.
  Pokud si nejste jisti, ponechte jej prázdné.
- Pole *Rel* nabízí několik možností. Pokud si nejste jisti, ponechte nastavení
  *Žádné*. Seznam dostupných možností najdete v článku *mdn web docs*
  [Atribut HTML: rel](https://developer.mozilla.org/en-US/docs/Web/HTML/Attributes/rel).
- Pole *Otevřít odkaz v...* nabízí jednoduchou volbu mezi možnostmi
  *Aktuální okno* a *Nové okno*. Nastavení prohlížeče určuje,
  zda se otevře nové samostatné okno nebo nová karta.
- Uložte článek a vyzkoušejte jej pomocí tlačítka Náhled na panelu nástrojů.

## Kontrola odkazu

V zobrazení stránky na webu zkontrolujte, zda odkaz vypadá dobře a správně funguje.
Vyzkoušejte jej také pomocí čtečky obrazovky!

## Odstranění odkazu

Odkaz lze odstranit několika způsoby. Metoda 1:
- Klikněte na odkaz.
- Výběrem ikony se třemi tečkami (...) otevřete rozšířenou nabídku editoru.
- Vyberte ikonu *Odstranit odkaz*.
- Uložte. Text zůstane, ale odkaz bude odstraněn.

Metoda 2:
- Poklepejte na odkaz.
- V malé místní nabídce vyberte ikonu Odkaz.
- V dialogovém okně Vložit/Upravit odkaz odstraňte obsah pole URL.
- Uložte. Text zůstane, ale odkaz bude odstraněn.

Metoda 3:
- Odstraňte text obsahující odkaz. Odkaz i text budou odstraněny.

Metoda 4:
- Vyberte odkaz. 
- Vyberte tlačítko TinyMCE Upravit / Odkaz.
- V dialogovém okně Vložit/Upravit odkaz odstraňte obsah pole URL.
- Uložte. Text zůstane, ale odkaz bude odstraněn.

## Změna odkazu

Pomocí kterékoli z výše popsaných metod otevřete dialogové okno Vložit/upravit
odkaz a vložte novou adresu URL odkazu. Nezapomeňte: vždy je nejlepší zkopírovat
adresu URL z adresního řádku okna nebo karty prohlížeče zobrazující cílovou
stránku a vložit ji do pole URL formuláře Vložit/upravit odkaz.

*Přeložil openai.com*