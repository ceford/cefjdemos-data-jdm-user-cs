<!--
{
    "source": "https://docs.joomla.org/Debugging_a_translation",
    "title": "Lad\u011bn\u00ed p\u0159ekladu",
    "description": " ",
    "author": ""
}
-->

## Jazykové soubory Joomla

Kdykoli má být na obrazovku vypsán nějaký text, programátoři Joomla vloží
jazykovou konstantu, například JYES nebo JNO. Během vykreslování se načtou
jazykové soubory s překlady v příslušném jazyce. Jazykové soubory vždy končí
příponou `.ini`. Některé základní příklady naleznete v souboru
languages/en-GB/joomla.ini. Řádky začínající středníkem jsou ignorovány. Lze je
použít pro komentáře. Zbývající řádky se skládají z dvojic klíč="hodnota".
Každý jazyk má stejnou sadu klíčů, ale hodnoty obsahují příslušné překlady.

Každé rozšíření Joomla má vlastní jazykové soubory, takže jich jsou celkem
stovky. Někdy se vyskytnou problémy, například chybějící jazykové konstanty,
špatně napsané jazykové konstanty nebo syntaktické chyby v překladových
řetězcích, kvůli kterým může být celý jazykový soubor neplatný.

## Ladění jazyka

Joomla poskytuje několik užitečných mechanismů ladění, které mohou usnadnit
vyhledávání nepřeložených řetězců a diagnostiku problémů s překlady jazyků
v nainstalovaných rozšířeních. Chcete-li je vyzkoušet:

Z domovského ovládacího panelu:

* Vyberte tlačítko **Globální konfigurace** v panelu *Systém*.
* Vyberte panel *Systém* a nastavte **Ladění jazyka** na **Ano**.
* **Zobrazení jazyka** je obvykle nastaveno na **Hodnota**. Pokud je nastaveno na **Konstanta**,
rozvržení je narušeno dlouhými konstantami, které se nezalamují.

Když je ladění jazyka aktivní, všechny překládatelné hodnoty se zobrazují
ohraničené speciálními znaky, které označují jejich stav:

* `**Joomla CMS**` Text ohraničený dvěma hvězdičkami označuje, že v jazykovém
souboru byla nalezena shoda a konstanta byla přeložena.
* `??Joomla CMS??` Text ohraničený dvojicemi otazníků označuje, že konstanta
je přeložitelná, ale v jazykovém souboru nebyla nalezena žádná shoda.
* `Joomla CMS` Text bez okolních znaků označuje, že hodnota není
přeložitelná.                                                           |

## Ladění systému

Další informace o ladění jazyka lze získat aktivací
ladění systému.

Z domovského ovládacího panelu:

* Vyberte **Pluginy** a poté vyhledejte a aktivujte plugin **Systém – Ladění**.
* Znovu vyberte domovský ovládací panel a poté...
* Vyberte tlačítko **Globální konfigurace**.
* Vyberte panel *Systém* a nastavte **Ladění systému** na **Ano**.

Když je aktivní **Ladění systému**, všechny obrazovky obsahují v dolní části
každé stránky další informace o ladění. Ty lze rozbalit pomocí ikony Joomla
a horní okraj lze přetáhnout svisle, aby se zobrazilo více řádků.

Informace o ladění jsou rozděleny do několika nadpisů:

* **J! Info** Základní informace o instalaci.
* **Požadavek** Pole požadavku serveru.
* **Relace** Informace o relaci.
* **Profil** Doba potřebná k provedení kódu až po různá označovací
místa v kódu.
* **Dotazy** Dotazy SQL provedené během vytváření stránky.
* **Načteno.** Seznam všech jazykových souborů načtených během vytváření
stránky včetně úplných informací o cestách. To může být užitečné pro
kontrolu, zda byly načteny očekávané soubory.
* **Nepřeložené** Seznam všech nalezených nepřeložených konstant a
pravděpodobné umístění souboru podle místa, kde bylo volání překladu
provedeno.
* **Chyby**

## Plugin Systém – Ladění

Tento systémový plugin řídí, co se zobrazuje, když je v **Globální
konfiguraci** aktivováno ladění. Pro překladatele jsou důležitá tři
nastavení.

Na kartě **Jazyk**:

![plugin systému ladění](../../../cs/images/languages/debugging-a-translation/01-languages-debug-plugin.png)

* **Chyby při analýze jazykových souborů** Zobrazí chybu, pokud se jazykový
soubor nepodaří načíst.

- **Jazykové soubory**. Pokud je nastaveno na *Zobrazit*, pak ...
- **Jazykový řetězec** Pokud je nastaveno na *Zobrazit*, pak ...
- **Odebrat první slovo**.
- **Odebrat od začátku**
_ **Odebrat od konce**

**Následující vysvětlení vyžaduje revizi!**

Upozorňujeme, že nepřeložené řetězce zobrazí pouze hodnotu předanou příslušné
metodě **Text**. Například s následujícím kódem:

    echo Text::_( 'Reports Import Configuration' );

Pokud není přeložen, zobrazí se:

    # /administrator/components/com_reports/views/reports/tmpl/default.php
    REPORTS IMPORT CONFIGURATION=Reports Import Configuration

Pokud je předpona klíče Strip Key nastavena na hodnotu „Reports“, zobrazení
se mírně změní:

    # /administrator/components/com_reports/views/reports/tmpl/default.php
    REPORTS IMPORT CONFIGURATION=Import Configuration

Upozorňujeme, že zobrazená cesta je pouze nejlepším odhadem založeným na
volání funkce PHP *debug_backtrace*. Někdy je přesná, někdy nikoli a existují
také případy, kdy nebylo možné určit žádný soubor. V takových případech se
musíte řídit vlastním úsudkem.

*Přeložil openai.com*