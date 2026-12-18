<!--
{
    "source": "https://docs.joomla.org/Smart_Search_on_large_sites",
    "title": "Inteligentn\u00ed vyhled\u00e1v\u00e1n\u00ed na velk\u00fdch webech",
    "description": " ",
    "author": ""
}
-->

## Indexování webu

Inteligentní vyhledávání funguje tak, že vytváří a udržuje nezávislý index
vyhledávaných výrazů v několika databázových tabulkách. Problémem velkých webů
je, že proces indexování může být poměrně náročný na procesor, paměť a místo na
disku. I po počátečním vytvoření indexu mohou být náročné také přírůstkové
aktualizace. Dobrou zprávou je, že dotazování indexu je relativně rychlá a
nenáročná operace.

Inteligentní vyhledávání je vhodné pro většinu webů Joomla. Vyhledávání však
představuje pro velké weby specifické problémy. Je třeba mít na paměti, že
Inteligentní vyhledávání je vyhledávač implementovaný čistě v PHP a pro
obzvláště velké weby může být vhodnější použít samostatný vyhledávač, jako je
Solr.

Chcete-li používat Inteligentní vyhledávání na velkém webu, pravděpodobně
budete muset upravit některá nastavení konfigurace. Následují obecné rady
týkající se toho, na co si dát pozor a co zkusit upravit.

## Vždy používejte indexer CLI

Protože počáteční proces indexování může trvat dlouho, je nejlepší spustit
indexer z příkazového řádku, abyste předešli problémům s vypršením relací
prohlížeče. Indexer CLI nevyprší bez ohledu na to, jak dlouho dokončení trvá,
a v případě problémů jej lze snadno přerušit. Kromě toho jsou chybové zprávy
v indexeru CLI viditelné, zatímco při spuštění z administrace mohou být skryté.

Chcete-li použít CLI, otevřete terminál, přepněte se do složky cli v kořenovém
adresáři webu a zadejte následující příkaz:

```
php joomla.php finder:index
```

## Dávkování

Indexer rozděluje úlohu indexování do dávek obsahových položek. Ve výchozím
nastavení je velikost dávky nastavena na 50, což znamená, že v každé dávce bude
indexováno až 50 obsahových položek. Zvýšení velikosti dávky může proces
indexování potenciálně urychlit, ale bude využívat více paměti a případně i více
dočasného místa na disku.

## Problémy s nedostatkem paměti

Pokud indexeru dochází paměť, zkuste postupně provést následující úpravy,
dokud problém nevyřešíte.

1.  Zmenšete velikost dávky. Pokud máte obzvláště velké obsahové položky,
    indexeru může dojít paměť i při zpracování jediné obsahové položky, proto
    ji nejprve zkuste snížit na 5, a pokud paměť stále dochází, snižte ji na 1.
2.  Pokud můžete indexeru přidělit více paměti, udělejte to. Paměť přidělenou
    indexeru příkazového řádku můžete zvýšit pomocí dalšího parametru na
    příkazovém řádku. Chcete-li například zvýšit limit paměti na 256 MB,
    použijte následující příkaz a hodnotu *256M* nahraďte maximálním množstvím
    paměti, které můžete procesu ve svém systému bezpečně přidělit.
```php
    php -d memory_limit=256M joomla.php finder:index
```

3.  Pokuste se zjistit, které obsahové položky způsobují, že indexeru dochází
    paměť. Pokud to není zřejmé, můžete zkusit zakázat všechny pluginy
    Inteligentního vyhledávání kromě jednoho. Spuštění indexeru s povoleným
    pouze jedním pluginem najednou by mělo odhalit, které typy obsahu problém
    způsobují. V krajním případě zvažte rozdělení několika mimořádně velkých
    obsahových položek do samostatných položek. Pokud problém souvisí s
    vlastním typem obsahu, podívejte se do kódu pluginu a zvažte indexování
    menší části dostupného obsahu u každé položky.

## Problémy s nedostatkem místa na disku

Tabulky indexu Inteligentního vyhledávání mohou rychle narůst! Tabulka
*#__finder_links_termsX* obsahuje jeden řádek pro každý výraz nebo frázi u každé obsahové položky a jediný
článek Joomla obsahující 1000 slov obvykle způsobí přidání
přibližně 3000 řádků do těchto tabulek. Druhý článek podobné velikosti přidá
podobný počet řádků, i když oba články obsahují stejná slova. Web s desítkami
tisíc článků, z nichž některé mohou obsahovat tisíce slov, pravděpodobně
skončí s touto mapovací tabulkou obsahující miliony řádků. Za takových okolností
není neobvyklé, že tabulky indexu zabírají několik gigabajtů místa na disku.

Index obsahuje možnost volby mezi přesností vyhledávání a velikostí indexu. Když
máte v globálních možnostech komponenty povolenou volbu „Vyhledávat fráze“,
bude váš index větší, ale umožní také přesnější výsledky vyhledávání. Pokud ji
zakážete, index bude výrazně menší, ale nebude možné vyhledávat celé fráze.

## Poznámky

1.  V současné době neexistuje žádné zamykání souběžného přístupu, které by
    bránilo spuštění indexeru více než jedním procesem současně. To téměř jistě
    povede k poškození indexu. Index by mohlo potenciálně poškodit dokonce i
    uložení změn obsahové položky během provádění úplného indexování.

*Přeložil openai.com*