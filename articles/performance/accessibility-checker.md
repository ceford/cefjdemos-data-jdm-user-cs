<!--
{
    "source": "https://docs.joomla.org/jdocmanual?manual=user&heading=performance&filename=accessibility-checker.md",
    "title": "Kontrola p\u0159\u00edstupnosti",
    "description": " ",
    "author": ""
}
-->

## Systém – Joomla Accessibility Checker

Jedná se o základní plugin, který lze použít ke kontrole přístupnosti při vytváření
obsahu článků. Následující snímek obrazovky zobrazuje některá nastavení pluginu:

![Nastavení formuláře pluginu](../../../cs/images/performance/accessibility-checker/01-jooa11y-plugin.png)

Je-li nastavena možnost **Vždy zobrazovat** na *Zapnuto*, ikona hlášení se zobrazuje na každé
stránce webu. To je užitečné při vývoji, ale na ostrém webu by tato možnost nikdy neměla zůstat
zapnutá. Nastavte ji na *Vypnuto*!

Je-li možnost *Vždy zobrazovat* nastavena na *Zapnuto*, obsahuje každá stránka webu vpravo dole
ikonu s počtem problémů. Následující snímek obrazovky zobrazuje ikonu vybranou tak, aby zobrazila
informační panel. Obsahuje Osnovu stránky, komentáře ke čitelnosti a varování, které lze vybírat
jednotlivě. Několik příkladů:

![Kontrola přístupnosti webu](../../../cs/images/performance/accessibility-checker/02-jooa11y-problem-1.png)

![Kontrola přístupnosti editoru](../../../cs/images/performance/accessibility-checker/03-jooa11y-problem-2.png)

## Oprava problémů

Accessibility Checker je nástroj k identifikaci problémů. Problémy neopravuje.
To je na vás. Kontrola obsahuje některá nastavení, která můžete podle potřeby
zapnout nebo vypnout. Patří mezi ně kontrast, popisky formulářů, odkazy (pokročilé) AAA,
čitelnost AAA, tmavý režim a barevný filtr se simulací čtyř typů poruch barevného vidění.

Další informace najdete v přehledu Sa11y

Například u čitelnosti uvádí:

> Sa11y dokáže odhadnout skóre čitelnosti ze všech odstavců a obsahu seznamů.
Dobré skóre čitelnosti naznačuje, že je váš text srozumitelný a snadno stravitelný.
Vychází z průměrné délky vět a slov na stránce a používá vzorec známý jako
Fleschův test snadnosti čtení (Wikipedia). „Dobré“ skóre čitelnosti se pohybuje
mezi 60 a 100. Někdy může být obtížné dosáhnout dobrého skóre čitelnosti. U většiny
vašich stránek může být uvedeno „obtížné“. Nezapomeňte, že tato funkce slouží pouze
k odhadu čitelnosti vašeho obsahu. Měla by být používána pouze jako orientační
údaj, nikoli jako ukazatel shody. Sa11y vypočítává skóre čitelnosti na základě
veškerého obsahu odstavců (značky `<p>`) a seznamů (značky `<li>`). Nízké skóre
neovlivňuje stav úspěšnosti nebo neúspěšnosti v Sa11y.

*Přeložil openai.com*