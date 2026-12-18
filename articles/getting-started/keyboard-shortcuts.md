<!--
{
    "source": "https://docs.joomla.org/Keyboard_Shortcuts",
    "title": "Kl\u00e1vesov\u00e9 zkratky",
    "description": " ",
    "author": ""
}
-->

## Úvod

Klávesnici lze v rozhraní administrátora použít k vyvolání některých akcí,
které se obvykle provádějí pomocí myši nebo touchpadu. Například existují
klávesové zkratky pro uložení aktuální stránky, přechod na *Domovský panel* nebo otevření
formuláře *Možnosti*. 

Přehled všech zkratek se otevře postupným stisknutím kláves 
**J** a **X** (nikoli současně a nepoužívejte klávesu Shift,
která se běžně používá pro psaní velkých písmen). Pokud nezměníte nastavení pluginu,
musíte klávesy stisknout během 2 sekund.

Tato funkce je ve výchozím nastavení povolena. Lze ji zakázat nebo nakonfigurovat
v části **Administrátor → Systém → Pluginy → Systém – Klávesové zkratky**. 
V současnosti je jediným nastavením časový limit: jak dlouho bude systém čekat na
váš další vstup z klávesnice. Ve výchozím nastavení čeká 2000 milisekund (2 sekundy).

## Výchozí zkratky v Joomla

- J + A – Uloží aktuální obsah
- J + S – Uloží a zavře
- J + Q – Zruší aktuální stránku
- J + N – Stiskne tlačítko *Nový*
- J + F – Nastaví fokus do pole Hledat
- J + O – Přejde do Možností
- J + H – Otevře okno nápovědy (může vyvolat upozornění prohlížeče na vyskakovací okno)
- J + M – Přepne zobrazení panelu nabídek
- J + X – Zobrazí seznam dostupných klávesových zkratek
- J + D – Přejde přímo na Domovský panel

## Klávesové zkratky třetích stran – informace pro vývojáře

Ostatní vývojáři mohou také přidat své klávesové zkratky. Plugin Joomla vyvolává
událost *onLoadShortcuts*, kterou mohou používat i jiné pluginy.
Událost je třeba přidat do seznamu *getSubscribedEvents* uvnitř
pluginu. Přiřazená funkce může vypadat takto:

```php
    public function onLoadShortcuts(EventInterface $event): void {
       $shortcuts = $event->getArgument('shortcuts');
       $exampleShortcuts = array('example' => (object)['shortcut' => 'E', 'title' => 'Great Example', 'selector' => '#menu-collapse']);
       $event->setArgument('shortcuts',  array_merge($shortcuts, $exampleShortcuts));
    }
```

Věnujte zvýšenou pozornost části array_merge: Pokud již existující
zkratky nejsou sloučeny s novými, budou staré zkratky
přepsány.

Vývojáři mohou poskytnout pole s objekty zkratek:

    { shortcut: string, selector: string, title: string }

- *Shortcut* musí být vstup z klávesnice, jehož klávesy jsou odděleny znaménkem plus, např.
  `Y` nebo `ALT + Z + 7` (v současnosti zde skutečně neprobíhá žádné filtrování). Mějte
  na paměti, že každá sekvence zkratek začne klávesou **J**.
- *Selectors* jsou selektory CSS nebo adresy URL určující cíl. Pokud se
  jedná o prvek pro zadávání textu, zkratka do něj přesune fokus, stejně jako
  v případě vyhledávacího pole. Jinak se na prvek klikne nebo
  se zavolá příslušná adresa URL.
- *Title* se zobrazí v přehledu. Může jít například o název
  cíle.

## Důvody pro použití J + X

Někteří se možná ptají, proč bylo rozhodnuto používat postupné zkratky nebo
**J** jako začátek místo Ctrl či něčeho jiného. Hlavními důvody jsou přístupnost
a zabránění přerušení jiným softwarem. Například *Ctrl + S* by bylo vhodné
pro ukládání článku, ale prohlížeče tuto kombinaci již používají. Totéž se může
stát u čteček obrazovky nebo správců hesel. Bezpečnější možností proto bylo použít něco
specifického pro Joomlu, například **J** na začátku.

Dalším problémem je, že není vždy možné stisknout více
kláves současně. Windows k tomu nabízí režim Jedním prstem, ale
funguje pouze pro modifikační klávesy, jako jsou Shift, Ctrl a Alt. Plugin proto
používá postupné zadávání hned od začátku, díky čemuž jej může používat
více lidí i bez pomoci režimů operačního systému.

*Přeložil openai.com*