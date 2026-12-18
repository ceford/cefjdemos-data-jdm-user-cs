<!--
{
    "source": "https://docs.joomla.org/J4.x:Fields_and_Field_Groups",
    "title": "Pole a skupiny pol\u00ed",
    "description": " ",
    "author": ""
}
-->

## Úvod

Pole se používají k zobrazení dalších atributů článků, kontaktů
nebo uživatelů. Data se zadávají ve formuláři pro úpravu v administraci a
zobrazují se na webu. Příklad:

Představte si, že píšete články o aspektech přírody, někdy o květinách,
jindy o zvířatech. Jedním polem, které můžete chtít zaznamenávat a zobrazovat
u obou, je latinský název, pro který je potřeba textové pole. Dalším může být
prostředí: les, rybník, louka a podobně, pro které je potřeba rozbalovací
seznam. U květin můžete chtít zaznamenávat období kvetení pomocí 4 zaškrtávacích
polí, po jednom pro každé roční období, nebo 12 zaškrtávacích polí, po jednom
pro každý měsíc.

Prázdná pole ve vstupním formuláři se ve výstupu na webu nezobrazují, takže
byste mohli všechna pole ponechat v jednom dlouhém seznamu. Obvykle je však
lepší použít pro články kategorie, například Květiny a Zvířata. Pole lze
přiřadit více než jedné kategorii. Pole Latinský název a Prostředí by tedy
byla přiřazena oběma kategoriím, zatímco Období kvetení by bylo přiřazeno
pouze kategorii Květiny.

Pokud pole není přiřazeno ke skupině, zobrazí se ve formuláři pro úpravu
na kartě Pole. Pokud je pole přiřazeno ke skupině, zobrazí se na kartě
s tímto názvem. Pro skupinu Květiny se tedy zdá vhodné vytvořit skupinu polí
s názvem Údaje o květinách (nebo jen Květiny, i když používání stejného názvu
pro různé věci může být matoucí). Pro ostatní společná pole můžete použít
skupinu Příroda.

## Praktický příklad – Poznámky o přírodě

U článků o přírodě může kategorie článku a podkategorie pro jednotlivé větve
živého světa vypadat jako v následujícím příkladu:

![Kategorie článků o přírodě](../../../cs/images/fields/fields-and-field-groups/01-categories-list.png)

Některé zřejmé vlastnosti přírody, které je třeba zmínit:

- Kategorie Příroda je určena pro články, které pojednávají o přírodě obecně,
  nikoli o konkrétních typech rostlin nebo zvířat.
- Podkategorie jsou určeny pro články, které jsou konkrétnější, a mohou
  potřebovat vlastní podkategorie.
- Všechny formy života mají obecné názvy a latinské názvy.
- Květy a stromy mají období kvetení, výšku a šířku, zatímco ptáci
  a savci nikoli.
- Ptáci mají rozpětí křídel a délku, zatímco savci mají výšku a délku.
- Barva může být stálá nebo proměnlivá. 

Smyslem je, že může být nutné nastavit pole nebo skupiny polí pro
společné vlastnosti, jako je latinský název, a samostatné skupiny polí pro
jednotlivé kategorie přírody.

## Skupiny polí

Vytváření skupin polí pro články je velmi jednoduché: 

- V nabídce administrace vyberte **Obsah → Skupiny polí**
- Na panelu nástrojů vyberte tlačítko **Nový**. 
- Zadejte vhodný **Název**.
- Zadejte **Popis**. Ten se zobrazí pod polem ve formuláři pro úpravu článku,
  pokud je vybrána možnost *Přepnout vloženou nápovědu*.
- Na panelu nástrojů vyberte **Uložit a zavřít**. 

![Seznam skupin polí obsahu](../../../cs/images/fields/fields-and-field-groups/02-field-groups-list.png)

### Řazení

Při zadávání údajů článku se skupiny polí zobrazí v pořadí uvedeném
v tomto seznamu. Pořadí změníte přetažením položek.

## Pole

Chcete-li vytvořit nové pole článku, vyberte v nabídce administrace
**Obsah → Pole** a vyplňte formulář. Některé příklady jsou znázorněny
níže.

### Text – Latinský název

Všimněte si, že na snímku obrazovky níže bylo toto pole přiřazeno ke skupině
polí Příroda a ke kategorii Příroda. Tím je zajištěno, že se vždy zobrazí
v článcích v kategorii Příroda a v jakékoli podkategorii.

![Textové pole – latinský název ve skupině Příroda](../../../cs/images/fields/fields-and-field-groups/03-latin-name.png)

### Zaškrtávací políčka – Období kvetení

Ve formuláři pro úpravu článku se zobrazí zaškrtávací políčka, pomocí kterých
vyberete období kvetení. V zobrazení článku budou uvedena pouze ta, která
jsou zaškrtnuta. Pokud například zaškrtnete jaro a léto, výstup zobrazí
Období kvetení: jaro, léto.

Všimněte si, že na tomto snímku obrazovky bylo pole přiřazeno ke skupině
Květiny a ke kategorii Květiny. To by mělo zajistit, že se pole bude
zobrazovat pouze v článcích o květinách.

![Pole se zaškrtávacími políčky – období kvetení](../../../cs/images/fields/fields-and-field-groups/04-propagation.png)

### Barva – Color

Aby to bylo ještě matoucí, název typu pole je Color (americký pravopis),
ale označení v dokumentaci je Colour (britský pravopis).

![Pole Barva](../../../cs/images/fields/fields-and-field-groups/05-colour.png)

Pole Barva je přiřazeno ke skupině polí Příroda a ke kategorii Příroda,
protože není jedinečné pro květiny.

### Celé číslo – Odolnost

Odolnost rostliny lze vyjádřit celým číslem od 1 do 7. Neexistuje žádné pole
pro reálné číslo, takže délka a šířka mohou být celá čísla s měřítkem
(cm, m nebo ft) uvedeným ve štítku. Na kartě *Možnosti* jsou nastavení
*Předpona* a *Přípona*. Pokud neexistuje zřejmý horní limit, ponechte pole
*Poslední:* prázdné.

![Pole odolnosti](../../../cs/images/fields/fields-and-field-groups/06-hardiness.png)

Odolnost RHS je vlastnost obvykle používaná u květin!

S polem pro celé číslo je problém. Vždy obsahuje nějakou hodnotu, a proto se
vždy zobrazuje ve výstupu. Tento problém můžete obejít pomocí přepsání šablony
pro *Pluginy / Celé číslo*. Můžete například použít hodnotu nad nebo pod
očekávanými limity, aby se pole ve výstupu vynechalo.

## Formulář úprav článku

Když se otevře formulář Články: Nový, výchozí kategorií je
Nezařazené a karty formuláře neobsahují položky Pole a Květiny.
Vyberte kategorii Květiny a formulář se znovu načte s těmito kartami.

### Karta Příroda

![Karta přírody článku o zvonku](../../../cs/images/fields/fields-and-field-groups/07-field-article-bluebell-nature-tab.png)

- **Latinský název** Jedná se o textové vstupní pole, takže stačí zadat
  latinský název libovolné životní formy, které se článek týká. Kategorie
  Příroda však zahrnuje život obecně i konkrétní zvířata nebo rostliny. Toto
  pole proto není *povinné*.
- **Barva** Pole pro výběr barvy umožňuje zadat hexadecimální hodnotu pomocí
  klávesnice nebo vybrat barvu pomocí nástroje pro výběr barvy. Hexadecimální
  číslo má formát xrrggbb, kde rr jsou hodnoty červené, gg zelené a bb modré
  barvy. Ve výstupu web zobrazí hexadecimální hodnotu, což není příliš
  užitečné!

### Karta Květiny

![Karta přírody článku o zvonku](../../../cs/images/fields/fields-and-field-groups/08-field-article-bluebell-flowers-tab.png)

- **Období kvetení** Pole se zaškrtávacími políčky – zvonky jsou známé
  jarní květiny, takže je vhodné zaškrtnout jedno políčko.
- **Odolnost** Pole pro celé číslo. Zde je problém – není k dispozici žádný
  způsob, jak toto pole ponechat prázdné. Proto je vždy obsaženo ve výstupu,
  a to i u obecnějších článků o květinách, kde není vhodné. Existuje řešení
  pomocí přepsání šablony.

## Výsledek na webu

Podívejte se na výsledek zobrazený na vašem webu. V tomto příkladu byla
vytvořena jedna položka nabídky článku:

![Zobrazení článku o zvonku na webu](../../../cs/images/fields/fields-and-field-groups/09-field-article-bluebell-site.png)

### Hexadecimální barva

Výchozí zobrazení dat je hexadecimální hodnota barvy, která není příliš
užitečná. Jednoduchým řešením je vytvořit přepsání šablony pro plugin fields /
color, což je znázorněno na snímku obrazovky výše.

Stačí nahradit tento řádek:
```
echo htmlentities($value);
```

těmito řádky:
```
if (is_array($value)) {
  $list = [];
  foreach ($value as $v) {
    $x = htmlentities($v);
    $list[] = '<span class="ps-5 pe-5" style="background-color: ' . $x . ';">&nbsp</span> ' . $x;
    echo implode(', ', $list);
  }
} else {
    $x = htmlentities($value);
    echo '<span class="ps-5 pe-5" style="background-color: ' . $x . ';">&nbsp</span> ' . $x;
}
```

A před hexadecimální hodnotou se zobrazí vzorek s barvou pozadí odpovídající
dané hodnotě.

*Přeložil openai.com*