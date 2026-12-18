<!--
{
    "source": "https://docs.joomla.org/J4.x:Article_Lists",
    "title": "\u010cl\u00e1nek: \u00dapravy \u2013 seznamy",
    "description": " ",
    "author": ""
}
-->

## Typy seznamů

HTML má tři typy seznamů:

- Neuspořádané seznamy jsou často stylizovány odsazením a odrážkou,
  jako tento seznam.
- Uspořádané seznamy jsou podobné, ale jsou označeny čísly.
- Definiční seznamy se skládají z názvů a definic.

Odrážky a čísla přidává prohlížeč na základě výběru stylů. Uživatel nesmí zadávat
žádný text odrážek ani čísel, protože by byl považován za součást seznamu. Editor
TinyMCE obsahuje ikony pro použití běžných stylů odrážek a typů číslování.
Definiční seznamy jsou složitější a je nutné je vytvořit ručně.

Seznamy mohou obsahovat další seznamy na libovolné úrovni, i když hluboce
odsazené seznamy se obtížně čtou, takže je nejlepší držet se jedné nebo dvou úrovní.

## Snímky obrazovky

Následující snímek obrazovky zobrazuje neuspořádaný seznam se dvěma úrovněmi odsazení.
Zobrazuje také úplnou sadu nástrojů, která se otevře výběrem tlačítka se třemi tečkami (...)
na konci prvního řádku ikon nástrojů.

### Seznamy s odrážkami

K dispozici jsou tři styly: 

- Vyplněný kruh je výchozí.
- Prázdný kruh.
- Vyplněný čtverec.

Šipka dolů napravo od ikony seznamu s odrážkami otevře malý panel,
ve kterém lze vybrat preferovaný styl pro vybranou položku seznamu:

![Nástroje pro úpravu seznamu s odrážkami](../../../cs/images/articles/article-lists/01-articles-edit-list-bullets.png)

Ikona seznamu funguje jako přepínač. Pokud je kurzor v odstavci a vyberete odrážku,
odstavec se stane položkou seznamu. Pokud odrážku vyberete znovu,
položka seznamu se vrátí na odstavec.

Pokud jsou vybrány dva nebo více odstavců a vyberete ikonu seznamu, každý z
odstavců se stane položkou seznamu. Chcete-li vytvořit odsazený seznam, vyberte
nástroj *Zvětšit odsazení* napravo od nástrojů seznamu. Ve výchozím nastavení
odsazená položka seznamu převezme následující styl seznamu. 

Postup vytvoření odsazených seznamů ze snímku obrazovky je tedy následující:

- Zadejte každý z výrazů jako odstavec obsahující jediné slovo.
- Vyberte všechny odstavce, které mají být převedeny na seznam s odrážkami.
- Vyberte ikonu *Seznam s odrážkami*.
- Vyberte první skupinu výrazů, které mají být odsazeny.
- Vyberte ikonu *Zvětšit odsazení*.
- Vyberte druhou skupinu výrazů, které mají být odsazeny.
- Vyberte ikonu *Zvětšit odsazení*.

### Číslované seznamy

K dispozici je šest stylů:

- Čísla: 1, 2, 3 ...
- Písmena: a, b, c ...
- Řecké znaky: &alpha;, &beta;, &gamma; ...
- Malá římská čísla: i, ii, iii ...
- Velká písmena: A, B, C ...
- Velká římská čísla: I, II, III ...

![Nástroje pro úpravu číslovaného seznamu](../../../cs/images/articles/article-lists/02-articles-edit-list-numbers.png)

Číslované seznamy fungují trochu jinak. Když je položka seznamu odsazena, převezme
první číselnou hodnotu a čísla ve zbytku seznamu se posunou nahoru, takže
seznam má vždy správné číslování.

### Kombinované seznamy

Systém číslování lze změnit na každé úrovni. Můžete například nastavit,
aby první úroveň používala číselné hodnoty a druhá úroveň odrážky,
řecké znaky nebo cokoli jiného.

Pravděpodobně bude nejlepší si se seznamy experimentovat a zjistit, jak je lze upravovat.

## Definiční seznamy

Definiční seznamy se skládají z *názvu definice* a jednoho nebo více
*popisů definice*, po nichž následuje další *název definice* a jeho
*popis*. Hodí se pro *glosář* nebo jakoukoli sadu dvojic
klíč / hodnota. Definiční seznam vytvoříte takto:

- Vyberte tlačítko *Přepnout editor* a zobrazte značky HTML článku.
- Zadejte značky definičního seznamu. Zde je příklad:
```html
<dl>
<dt>Amphibian</dt>
<dd>Cold-blooded vertebrate that lays eggs in water and has an aquatic laval stage.</dd>
<dt>Reptile</dt>
<dd>Cold-blooded vertebrate that lays eggs on land.</dd>
</dl>
```

Uložte výsledek a zobrazte jej v náhledu.

*Přeloženo pomocí openai.com*