<!--
{
    "source": "https://docs.joomla.org/Setting_up_automatic_Smart_Search_indexing",
    "title": "Indexov\u00e1n\u00ed chytr\u00e9ho vyhled\u00e1v\u00e1n\u00ed",
    "description": " ",
    "author": ""
}
-->

## Automatické indexování

Ačkoli je index chytrého vyhledávání automaticky aktualizován
pokaždé, když jsou položky obsahu upraveny, existují okolnosti, za kterých
je nutné Indexer spustit znovu. Můžete to provést ručně pomocí tlačítka *Index*
na panelu nástrojů na stránce *Chytré vyhledávání: Indexovaný obsah*. Pokud však potřebujete
obsah indexovat znovu automaticky, je možné Indexer spustit také
z rozhraní příkazového řádku. Díky tomu je obzvlášť pohodlné spouštět
Indexer z úlohy *cron*.

V adresáři cli je příkazový řádek následující:

```
php joomla.php finder:index
```

Typický výstup Indexeru spuštěného z příkazového řádku vypadá takto:

```sh
    Smart Search INDEXER
    ============================

    Starting Indexer
    Setting up Finder plugins
    Setup 154 items in 0.094 seconds.
     * Processed batch 1 in 0.213 seconds.
     * Processed batch 2 in 0.182 seconds.
     * Processed batch 3 in 0.177 seconds.
     * Processed batch 4 in 0.009 seconds.
    Total Processing Time: 0.676 seconds.
```

## Vyčištění před indexováním

Za běžných okolností spuštění Indexeru provede přírůstkovou aktualizaci
indexu. To znamená, že aktualizuje pouze index těch položek obsahu,
které se změnily od poslední aktualizace indexu. Neodstraní
položky z předchozího indexování pocházející z odinstalovaných zásuvných modulů.
Pokud tedy potřebujete před úplným
opětovným sestavením indexu zcela vymazat všechny existující položky indexu,
je nutné provést operaci „vyčistit a poté indexovat“.
To provedete přidáním argumentu `-- purge` do příkazového řádku, například takto:

    php joomla.php finder:index -- purge

Upozorňujeme, že tento příkaz se pokusí zachovat všechny statické filtry, které jste
nastavili, zatímco výběr možnosti **Údržba→Vymazat index** na panelu nástrojů
administrátorské části vaše statické filtry **nezachová**.

## Nastavení úlohy *cron*

Ačkoli podrobnosti přesahují rozsah tohoto článku, obecně
stačí zadat výše uvedený příkaz do správce úloh *cron*
a určit čas nebo časy, kdy se má úloha spustit. Pravděpodobně
bude nutné uvést úplnou cestu k Indexeru. Například takto:

    php /var/www/myjoomla/cli/joomla.php finder:index -- purge

Může být také nutné zadat úplnou cestu k příkazu php, například `/usr/local/opt/php@8.2/bin/php`.

## Problémy s nedostatkem paměti

Pokud váš web vyžaduje obzvlášť komplexní indexování, je možné, že
standardní přidělení paměti nebude k dokončení běhu Indexeru dostačující.
Paměť přidělenou Indexeru příkazového řádku můžete zvýšit pomocí dalšího
parametru na příkazovém řádku, například takto:

    php -d memory_limit=256M joomla.php finder:index

Hodnotu `256M` nahraďte hodnotou, která odpovídá vašim okolnostem.

Indexer příkazového řádku používá stejné parametry jako Indexer na stránce **Chytré
vyhledávání: Indexovaný obsah**. Parametry můžete změnit pomocí tlačítka Možnosti
na panelu nástrojů této stránky. Upozorňujeme, že pole **Velikost dávky indexeru**
a **Limit paměťové tabulky** ovlivňují množství paměti využívané Indexerem.

*Přeložil openai.com*