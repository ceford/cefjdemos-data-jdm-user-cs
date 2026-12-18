<!--
{
    "source": "https://docs.joomla.org/Smart_Search_configuration_options",
    "title": "Mo\u017enosti inteligentn\u00edho vyhled\u00e1v\u00e1n\u00ed",
    "description": " ",
    "author": ""
}
-->

## O možnostech

Možnosti umožňují spravovat globální nastavení inteligentního vyhledávání. Nastavení
možností dědí zobrazení, ale nastavení v položce nabídky přepíší globální
nastavení.

Panel možností je rozdělen na dvě části. Po dokončení úprav vyberte
tlačítko Uložit, jinak vyberte tlačítko Zrušit, chcete-li všechny změny
zahodit.

## Možnosti vyhledávání

Možnosti vyhledávání řídí chování formulářů vyhledávání a výsledků vyhledávání
pro front-end Finderu.

- **Popis výsledku** – Tato možnost určuje, zda se mají výsledky vyhledávání
  zobrazovat s popisy. Výchozí hodnota je Zobrazit.
- **Délka popisu** – Tato možnost určuje maximální počet znaků v popisech
  výsledků vyhledávání. Popisy se zkrátí na maximální délku, ale zkrácení se
  vždy provede na poslední mezeře, aby nedošlo k rozdělení slova. Účinné pouze,
  pokud je možnost Popis výsledku nastavena na Zobrazit. Výchozí hodnota je
  255 znaků.
- **URL výsledku** – Tato možnost určuje, zda se mají pod popisem zobrazovat
  URL výsledků vyhledávání (pokud je tato funkce povolena). Výchozí hodnota je
  Zobrazit.
- **Pokročilé vyhledávání** – Tato možnost určuje, zda se mají zobrazovat
  možnosti pokročilého vyhledávání. Výchozí hodnota je Zobrazit.
- **Rozbalit pokročilé vyhledávání** – Možnosti pokročilého vyhledávání jsou
  umístěny ve sbalitelném kontejneru. Tato možnost určuje, zda má být kontejner
  s možnostmi pokročilého vyhledávání ve výchozím nastavení rozbalený. Výchozí
  hodnota je Ne.
- **Filtry data** – Tato možnost určuje, zda se mají v možnostech pokročilého
  vyhledávání zobrazovat filtry data. Výchozí hodnota je Skrýt.
- **Popisky výsledků** – Tato možnost určuje, zda se mají výsledky vyhledávání
  zobrazovat s popisky. Vyžaduje nainstalované rozšíření JXtended Labels.
  Výchozí hodnota je Zobrazit.
- **Zvýraznit hledané výrazy** – Tato možnost určuje, zda se mají hledané výrazy
  ve výsledcích vyhledávání zvýrazňovat. Výchozí hodnota je Ano.

## Možnosti indexu

Možnosti indexu řídí chování indexeru používaného ke zpracování
a analýze obsahu pro vyhledávání. Většina nastavení, například
násobitel váhy a možnosti stemmingu, nevyvolá okamžité změny, protože
se používají během indexování a účinky změny těchto nastavení se projeví
až po vyprázdnění indexu a jeho opětovném spuštění.

- **Velikost dávky indexeru** – Tato možnost řídí velikost dávky indexeru.
  Indexer Smart Search rozděluje celý proces indexování do několika
  dávek, aby snížil zatížení serveru a zabránil překročení limitů paměti
  a doby provádění PHP. Pokud jsou indexované položky obsahu obzvláště
  krátké a/nebo je server obzvláště rychlý, může indexer zpracovat více
  položek v jedné dávce. Pokud jsou však indexované položky obsahu
  obzvláště dlouhé a/nebo je server obzvláště pomalý, musí indexer
  zpracovávat méně položek v jedné dávce. Výchozí hodnota je 50.
- **Limit paměťové tabulky** – Tato možnost řídí limit paměťové tabulky.
  Indexer Smart Search používá paměťové tabulky MySQL k dočasnému ukládání
  dat obsahu namísto ukládání dat do paměťových bufferů PHP, protože velké
  položky obsahu by rychle vyčerpaly výchozí limity paměti PHP. Paměťové
  tabulky MySQL však také mají nastavitelné limity velikosti a jejich
  změna není spolehlivá. Toto nastavení slouží k řešení paměťových tabulek
  s neobvykle malými limity velikosti a mělo by být upravováno pouze při
  výskytu chyb Table Full během indexování. Výchozí hodnota je 30 000.
  Pokud narazíte na chyby „table full“, zkuste tento parametr **snížit**.
  Optimální hodnota by měla vést k paměťovým tabulkám, které jsou o něco
  menší než parametr <a
  href="http://dev.mysql.com/doc/refman/5.1/en/server-system-variables.html#sysvar_max_heap_table_size"
  rel="nofollow noreferrer noopener"><em>max_heap_table_size</em></a>
  v MySQL, jehož výchozí hodnota je 16 megabajtů.
- **Násobitel váhy textu názvu** – Tato možnost řídí, jak velký vliv má
  text názvu na celkové skóre relevance výsledku vyhledávání. Výchozí
  hodnota je 1,7.
- **Násobitel váhy textu těla** – Tato možnost řídí, jak velký vliv má
  text těla na celkové skóre relevance výsledku vyhledávání. Výchozí
  hodnota je 0,7.
- **Násobitel váhy metadat** – Tato možnost řídí, jak velký vliv má text
  metadat na celkové skóre relevance výsledku vyhledávání. Výchozí
  hodnota je 1,2.
- **Násobitel váhy textu cesty** – Tato možnost řídí, jak velký vliv má
  text cesty/URL na celkové skóre relevance výsledku vyhledávání. Výchozí
  hodnota je 2,0.
- **Násobitel váhy ostatního textu** – Tato možnost řídí, jak velký vliv
  má ostatní text na celkové skóre relevance výsledku vyhledávání.
  Výchozí hodnota je 0,3.
- **Stemmer** – Tato možnost řídí, který jazykový stemmer se má používat
  během indexování. Stemmer pouze pro angličtinu je čistě implementován
  v PHP a nemá žádné závislosti. Stemmer Snowball vyžaduje rozšíření
  Stem PHP, ale poskytuje podporu pro 14 jazyků včetně dánštiny,
  němčiny, angličtiny, španělštiny, finštiny, francouzštiny, maďarštiny,
  italštiny, norštiny, nizozemštiny, portugalštiny, rumunštiny, ruštiny
  a turečtiny. Výchozí hodnota je Pouze angličtina.
- **Povolit protokolování** – během procesu indexování vytvoří soubor
  protokolu. Výchozí hodnota je ne.

*Přeložil openai.com*