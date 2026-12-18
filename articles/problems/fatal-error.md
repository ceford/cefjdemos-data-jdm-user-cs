<!--
{
    "source": "https://docs.joomla.org/J4.x:FatalError",
    "title": "Kritick\u00e1 chyba",
    "description": " ",
    "author": ""
}
-->

## Úvod

Čas od času může Joomla zobrazit chybovou stránku namísto stránky,
kterou jste očekávali. Existují dva typy chybových stránek:

- Systémová chybová stránka má červené pozadí. Zobrazí se, pokud dojde
  k závažné chybě před vykreslením šablony webu nebo administrace.
- Chybová stránka šablony vypadá jako běžná šablona webu nebo administrace,
  ale oblast obsahu je nahrazena chybovou zprávou. Zobrazí se, pokud k chybě
  dojde v kódu obsahu.

### Systémová chybová stránka

![Systémová stránka kritické chyby](../../../cs/images/problems/fatal-error/01-fatal-error.png)

### Chybová stránka šablony

![Chybová stránka šablony](../../../cs/images/problems/fatal-error/02-template-error.png)

## Jak problém vyřešit

Kritické chyby mohou mít řadu možných příčin. Zde je jen několik z nich:

- Změna u vašeho poskytovatele hostingu, například aktualizovaná verze PHP,
  která není kompatibilní s Joomlou nebo některým z vašich rozšíření.
- Problém s diskovým prostorem, využitím paměti nebo překročením časového
  limitu skriptu.
- Nově nainstalované nebo povolené rozšíření, které není kompatibilní
  s Joomlou. Vadný plugin může znemožnit přihlášení do administrace!

### Povolení ladění

Pokud vaše rozhraní administrace **stále** funguje:
- Přejděte na **Domovská stránka řídicího panelu → panel Systém → Globální konfigurace**. 
- Na kartě Systém nastavte *Ladění systému* na *Ano*. 
- Na kartě Server nastavte *Hlášení chyb* na *Maximum*. 
- Poté klikněte na *Uložit a zavřít*.

Pokud vaše rozhraní administrace **nefunguje**, upravte soubor
*configuration.php* v kořenové složce svého webu Joomla.

1.  Změňte oprávnění z *444* nebo *-r--r--r--* (nikdo nemá oprávnění
    k zápisu do souboru) na *644* nebo *-rw-r--r--* (oprávnění k zápisu má
    pouze vlastník).
2.  Upravte soubor v textovém editoru a nastavte `$debug` na `true` a 
    `$error_reporting` na `'maximum'`.
3.  *Uložte* soubor.

Po provedení změn znovu načtěte stránku, která chybu způsobovala. Nyní
byste měli vidět trasování zásobníku. Příklad:

![Chybová stránka šablony](../../../en/images/problems/fatal-error/03-template-error-stack-trace.png)

První položka v trasování zásobníku označuje místo, kde byla chyba
vyvolána. Někdy to stačí k identifikaci vadného rozšíření.
Někdy se vadné rozšíření nachází níže v trasování zásobníku. Možná vám
to nebude mnoho říkat, ale trasování zásobníku je neocenitelné pro odborníky,
kteří odpovídají na otázky na fórech Joomla.

Pokud dokážete identifikovat vadné rozšíření, zakažte ho. Pokud rozhraní
administrace funguje, můžete to provést jeho prostřednictvím. V opačném
případě použijte phpMyAdmin, vyhledejte rozšíření v databázové tabulce
`#__extensions` a nastavte jeho hodnotu `enabled` na `0`. Neměli byste
potřebovat zakázat žádné základní rozšíření Joomly.

## Asistent příspěvků na fóru

Chcete-li pomoci s řešením problémů, stáhněte si
[Asistenta příspěvků na fóru (FPA)](https://forumpostassistant.github.io/docs/) a
nahrajte ho do kořenové složky svého webu Joomla. Odkaz, pomocí kterého ho
lze najít, se nachází také poblíž horní části každé stránky fóra Joomla.
FPA je samostatný PHP skript, který analyzuje vaši instalaci Joomly
a informuje vás o tom, co by mohlo být v nepořádku. Znovu platí, že vám
to nemusí mnoho říkat, ale odborníci, kteří odpovídají na otázky na fórech,
vás mohou požádat, abyste jim ho poskytli.

## Úklid

Po vyřešení problému:

1.  Přejděte na **Domovská stránka řídicího panelu → panel Systém → Globální konfigurace**
2.  Vyberte kartu Systém a nastavte *Ladění systému* na *Ne*.
3.  Vyberte kartu Server a nastavte *Hlášení chyb* na *Výchozí nastavení systému*.
4.  *Uložte a zavřete*.
5.  Odstraňte Asistenta příspěvků na fóru.

Oprávnění souboru `configuration.php` se při uložení formuláře Globální
konfigurace nastaví pouze pro čtení (444 nebo *r--r--r--*). Není nutné
to provádět ručně.

*Přeložil openai.com*