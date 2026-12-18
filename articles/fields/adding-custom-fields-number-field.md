<!--
{
    "source": "https://docs.joomla.org/localhost",
    "title": "\u010c\u00edseln\u00e9 pole",
    "description": " ",
    "author": ""
}
-->

## Účel

Číselné pole poskytuje metodu pro zadání reálného čísla s možností připojit před číslo nebo za něj měnu či jiný symbol. Ovládací prvek lze použít jako celočíselné pole se šipkami pro zvýšení a snížení hodnoty s výchozím rozsahem od 1 do 100. Do pole však lze zadávat kladné i záporné reálné hodnoty. Příklad: `99.99` lze naformátovat tak, aby se koncovému uživateli zobrazilo jako `£99.99`. Nebo se `-273.15` může koncovému uživateli zobrazit jako `-273.15C`.

## Vytvoření pole

### Karta Obecné

![Vytvoření číselného pole](../../../cs/images/fields/adding-custom-fields-number-field/01-fields-number-edit.png)

- **Typ** Číslo, který po výběru nelze změnit.
- **Název** Jedinečný název pole.
- **Štítek** Přeložitelný štítek pole.
- **Popis** Volitelný přeložitelný popis pole.
- **Povinné** Nastavte na *Ano*, pokud je toto pole povinné.
- **Použít pouze v podformuláři** *Ano* nebo *Ne*.
- **Výchozí hodnota** Volitelná výchozí hodnota.
- **Minimum** Minimální hodnota, kterou lze zvolit pomocí šipek nahoru/dolů; výchozí hodnota je 1. Může jít o záporné číslo, proto ji nastavte na hodnotu nižší, než je nejnižší očekávané číslo, **jinak může výběr šipky dolů vymazat stávající číslo**.
- **Maximum** Maximální hodnota, kterou lze zvolit pomocí šipek nahoru/dolů; výchozí hodnota je 100. Nastavte ji na hodnotu vyšší, než je nejvyšší očekávané číslo, **jinak může výběr šipky nahoru vymazat stávající číslo**.
- **Velikost kroku** Velikost přírůstku přičteného k aktuální hodnotě pole nebo odečteného od ní pomocí šipek nahoru/dolů. Může jít o celé číslo, výchozí hodnota je 1, nebo o desetinné číslo, například 0.01. **Nastavte ji na nejmenší hodnotu, o kterou chcete hodnotu zvýšit nebo snížit**.
- **Formátovat jako měnu** Pokud je tato možnost vybrána, zobrazí se další pole:
    - **Symbol měny** Může jít o jediný symbol, například `£` nebo `$`, nebo o řetězec znaků, například `&deg;C`, který se zobrazí jako *&deg;C*.
    - **Pozice symbolu** Vyberte možnost *Před* nebo *Za* číslem.
    - **Počet desetinných míst** U měn obvykle 2, v jiných kontextech však může být hodnota jiná.

### Karta Možnosti

#### Panel Možnosti formuláře:

- **Zástupný text**  Text zástupného symbolu, který se zobrazí uvnitř pole jako nápověda pro uživatele týkající se požadovaného vstupu.
- **Třída pole** Volitelná třída přidaná do pole formuláře pro zadávání dat.
- **Třída štítku** Volitelná třída přidaná ke štítku pole.
- **Upravitelné v** Povolená rozhraní pro úpravy: *Web*, *Administrátor* nebo *Obojí*. 
- **Atribut Showon** Podmíněně zobrazí nebo skryje pole podle hodnoty jiných polí. 

#### Panel Možnosti zobrazení:

- **Třída zobrazení** Třída kontejneru pole ve výstupu.
- **Třída hodnoty** Třída hodnoty pole ve výstupu.
- **Štítek** *Zobrazit* nebo *Skrýt* štítek ve výstupu. Pokud je nastaveno na Zobrazit:
    - **Třída štítku (výstup)** Třída štítku ve výstupu.
- **Automatické zobrazení** Zda a kde pole zobrazit:
    - **Za nadpisem**
    - **Před obsahem zobrazení**
    - **Za obsahem zobrazení**
    - **Nezobrazovat automaticky**
- **Prefix** Text, který se zobrazí před hodnotou pole.
- **Sufix** Text, který se zobrazí za hodnotou pole.
- **Rozvržení** Seznam dostupných rozvržení.
- **Zobrazit pouze pro čtení** Volba *Převzít*, *Ano* nebo *Ne*.

#### Panel Chytré vyhledávání

- **Index vyhledávání** Volba, zda vyhledávat, a metoda vyhledávání.

### Karty Publikování a Oprávnění

Obsah těchto karet je samovysvětlující a je popsán na jiném místě.

## Zadávání dat

Zadávání dat: jednoduše zadejte požadovanou hodnotu. Tento příklad znázorňuje bod varu argonu:

![Zadávání dat do číselného pole](../../../cs/images/fields/adding-custom-fields-number-field/02-fields-number-data-entry.png)

**Pozor:** pokud je zadané číslo mimo minimální a maximální rozsah nastavený v možnostech vytvoření pole, při najetí kurzorem se v prohlížeči zobrazí štítek s upozorněním, ale poskytnutá informace není vynucována. Můžete zadat číslo mimo tento rozsah a bude přijato.

## Zobrazení dat

Následující obrázek ukazuje zobrazení položky se zápornou hodnotou:

![Zobrazení číselného pole na webu](../../../cs/images/fields/adding-custom-fields-number-field/03-fields-number-site.png)

*Přeložil openai.com*

