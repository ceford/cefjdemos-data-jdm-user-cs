<!--
{
    "source": "https://docs.joomla.org/J4.x:Deleting_an_Article",
    "title": "\u010cl\u00e1nky: Odstran\u011bn\u00ed",
    "description": " ",
    "author": ""
}
-->

## Úvod

V Joomla je odstranění článku dvoufázový proces. V první fázi se článek přesune
do *Koše*, odkud jej lze obnovit. Ve druhé fázi se odstraní z Koše, po čemž je
článek trvale odstraněn.

## Úvahy

Zvažte, proč chcete článek odstranit:

- Již jej nepotřebujete? Pokud ano, odstranění je s největší
  pravděpodobností správný postup.
- Je to článek, který by mohl být v budoucnu znovu použit? Může být velmi
  frustrující zjistit, že jste měli článek, který by byl dobrým výchozím
  bodem pro jiný, ale odstranili jste jej – zvažte místo toho jeho archivaci.

## Přesunutí článku do Koše

- V nabídce administrace vyberte **Obsah -> Články**.
- Zaškrtnutím políčka vyberte článek, který chcete odstranit. Článek
  **musí** být vybrán, aby se na panelu nástrojů aktivovalo tlačítko **Akce**.
- Na panelu nástrojů vyberte tlačítko **Akce**.
- V rozevírací nabídce vyberte **Koš**.

![Článek vybraný k přesunutí do koše](../../../cs/images/articles/articles-delete/01-articles-selected-to-trash.png)

Zobrazí se potvrzovací zpráva a článek zmizí z aktuálního seznamu článků,
protože ten běžně neobsahuje položky v koši.

## Filtrování pro obnovení nebo odstranění

V této fázi procesu ještě nebyl článek zcela odstraněn. To je užitečná funkce
pro případ, že jste článek odstranili omylem.

Zobrazení seznamu článků v koši:

- Vyberte tlačítko **Možnosti filtru**, čímž otevřete seznam filtrů.
- V seznamu *-- Vybrat stav --* vyberte **V koši**.

![Zobrazení článků v koši](../../../cs/images/articles/articles-delete/02-articles-trash-list.png)

### Obnovení

Pokud jste změnili názor, můžete ve sloupci *Stav* vybrat symbol **V koši**.
Článek se vrátí do stavu *Publikováno* a zmizí ze seznamu článků v koši.

### Odstranění

Zaškrtněte políčko v levém sloupci údajů o článku. Tím se na panelu nástrojů
aktivují tlačítka *Akce* a *Odstranit*. Tlačítko *Akce* umožňuje použít stejnou
akci na všechny vybrané články. Pokud jste si opravdu jisti:

1.  Na panelu nástrojů vyberte tlačítko *Odstranit*. Zobrazí se dialogové okno:<br>
    <div class="alert alert-light">
    Opravdu chcete odstranit? Potvrzením trvale odstraníte
    vybranou položku (položky)!</div>
2.  Výběrem **OK** potvrďte akci a článek bude odstraněn z Koše.
    Článek bude odstraněn z databáze. Je pryč, trvale!
3.  Výběrem tlačítka **Vymazat** vedle **Možnosti filtru** se vraťte
    k nefiltrovanému seznamu **Články**.

## Tipy

- Pamatujte, že odstranění článku není totéž jako jeho archivace.
  Jakmile je odstraněn z Koše, je navždy pryč.
- Pokud jste článek odstranili omylem, ale ještě jste jej neodstranili z
  Koše, můžete změnit jeho stav. Můžete jej nastavit na
  *Archivováno*, *Publikováno* nebo *Nepublikováno*.
- Joomla vám nedovolí uložit více než jeden článek se stejným
  aliasem. Pokud je článek odstraněn, ale zůstává v Koši, stále existuje. Pokud
  se pokusíte uložit článek a zobrazí se chyba uvádějící, že alias
  již existuje, může se nacházet v Koši! Proto byste jej měli buď
  z koše odstranit, nebo pro nový článek zadat jiný alias.
- Joomla uchovává předchozí verze článku, pokud není funkce Verze zakázána. Pokud
  odstraňujete článek, protože se nějakým způsobem „porouchal“, zkuste jej
  vrátit na předchozí verzi.

*Přeložil openai.com*