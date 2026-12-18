<!--
{
    "source": "https://docs.joomla.org/J4.x:Template_SVG_Logos",
    "title": "\u0160ablonov\u00e1 loga SVG",
    "description": " ",
    "author": ""
}
-->

## Logo Cassiopeia

Výchozí šablona webu Joomla 4, Cassiopeia, používá jako logo značky slovo CASSIOPEIA.
Zobrazuje se v horní části každé stránky, pokud ve formuláři Šablony: Upravit styl
na kartě Pokročilé nenastavíte možnost Značka na Ne nebo nepoužijete
místo grafiky slovo v titulku. Toto slovo je ve skutečnosti soubor
škálovatelné vektorové grafiky (SVG). Můžete zvolit alternativní grafiku, ale vytvoření
a použití alternativního loga SVG je poměrně složité. Tato stručná sada
pokynů vám může pomoci.

## Inkscape

Inkscape je open source aplikace pro vektorovou grafiku fungující na různých platformách,
což znamená, že si ji můžete zdarma stáhnout a používat v systému Linux, Mac nebo
Windows. Začněte tedy návštěvou webu Inkscape a stáhněte si
verzi pro svůj notebook nebo stolní počítač. Spusťte Inkscape a můžete
začít vytvářet logo značky SVG. Níže uvedený snímek obrazovky zobrazuje Inkscape
v průběhu vytváření nového loga SVG.

![vytváření loga v Inkscape](../../../en/images/templates/template-svg-logos/01-templates-svg-logos-inkscape.png)

## Pokyny

Pro tento článek je potřeba logo, které zobrazuje **GREEN CASSIOPEIA** ve
stejné velikosti jako **CASSIOPEIA** ve výchozím logu, tedy s výškou 32 pixelů:

1.  Spusťte Inkscape, nastavte okno na pohodlnou velikost a vyberte Zobrazení /
    Přiblížení / Přizpůsobit stránce
2.  Vyberte textový nástroj označený písmenem A na levém panelu nástrojů
3.  Vyberte Arial, tučné písmo, 40 a px
4.  Tažením vytvořte rámeček zabírající většinu šířky stránky
5.  Zadejte text: GREEN CASSIOPEIA
6.  Vyberte Zobrazení / Přiblížení výběru
7.  Vyberte nástroj Výběr označený šipkou – v horní části levého panelu
    nástrojů
8.  Zamkněte hodnoty vodorovné a svislé velikosti – symbol zámku v
    horní liště
9.  Nastavte měrnou jednotku na px
10. Změňte výšku na 32 – logo se změní na novou velikost
11. Vyberte Cesta / Objekt na cestu – nic viditelného se nezmění, ale slova
    již nebudou textem
12. Vyberte Soubor / Vlastnosti dokumentu
13. Vyberte Změnit velikost podle obsahu
14. Pro lepší zobrazení oddalte náhled
15. Nastavte výplň na bílou – klikněte na bílý čtvereček ve spodní paletě
    barev
16. Soubor / Uložit do
    local-site-root/images/headers/green-cassiopeia-optimised.svg
    1.  Pokud soubor uložíte jinam, budete k nahrání souborů SVG muset použít správce
        souborů nebo FTP. Komponenta Média může soubory SVG používat,
        v současnosti je však nenahraje.
17. V seznamu typů souborů ve spodní části dialogu Uložit vyberte
    Optimalizované SVG (.svg).
18. Uložte soubor a ve formuláři Výstup optimalizovaného SVG potvrďte OK pro všechny výchozí hodnoty
19. Nastavte některé možnosti administrátora Joomla, aby bylo možné používat soubory SVG
20. Přejděte na Obsah / Média / Možnosti
    1.  K Povoleným příponám přidejte: ,svg
    2.  K Povoleným příponám obrázků (typy souborů) přidejte: ,svg
    3.  K Povoleným typům MIME přidejte: ,image/svg+xml
21. Uložte změny a zavřete
22. Přejděte na Systém / Šablony webu / Možnosti
    1.  K Platným formátům obrázků přidejte: ,svg
23. Uložte změny a zavřete
24. Přejděte na Systém / Styly šablon webu
25. Vyberte svou šablonu
26. Na kartě Pokročilé použijte v poli Logo tlačítko Vybrat a vyhledejte nově vytvořené
    logo
27. Uložte změny a znovu načtěte stránku webu

![výsledek vytváření loga v Inkscape](../../../en/images/templates/template-svg-logos/02-templates-svg-logos-inkscape-result.png)

*Přeloženo pomocí openai.com*