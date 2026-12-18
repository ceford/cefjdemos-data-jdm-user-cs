<!--
{
    "source": "https://docs.joomla.org/Purging_expired_cache_files",
    "title": "Vy\u010di\u0161t\u011bn\u00ed pro\u0161l\u00e9 mezipam\u011bti",
    "description": " ",
    "author": ""
}
-->

## Soubory mezipaměti

Soubory mezipaměti jsou dočasné soubory, které se vytvářejí za účelem zlepšení
výkonu vašich stránek. Musíte zajistit, aby byly soubory mezipaměti, jejichž
platnost vypršela, a proto již nejsou potřebné, ze systému odstraněny.
Jinak vám nakonec dojde místo na disku.

Prošlé soubory mezipaměti lze vyčistit z rozhraní administrátora nebo
z rozhraní příkazového řádku (CLI).

## Vyčištění – metoda administrátora

Na *domovském panelu*
* V panelu *Systém* vyberte možnost **Mezipaměť**.
* Na stránce *Údržba: Vymazat mezipaměť* vyberte na panelu nástrojů tlačítko
**Vymazat prošlou mezipaměť**.

## Vyčištění – metoda příkazového řádku

Otevřete okno terminálu a přejděte do adresáře cli v kořenovém adresáři vašeho webu.
Pokud nevíte, jaké příkazy CLI jsou k dispozici, zadejte následující příkaz:
```bash
php joomla.php
```

Zobrazí se seznam dostupných příkazů. Příkaz `cache` je:
```bash
php joomla.php cache:clean
```

Měla by se zobrazit zelená potvrzovací zpráva nebo případně kaštanová chybová zpráva.

## Automatické vyčištění prošlých souborů mezipaměti

Prošlé soubory mezipaměti můžete automaticky čistit pomocí úlohy cron. Poskytovatelé
hostingových služeb to usnadňují tím, že poskytují formulář pro výběr, jak často se
má úloha spouštět, a příkazu, který se má použít. Můžete tedy nastavit cron tak, aby
se každý den spouštěl v 05:00 pomocí následujícího příkazu:
```
 /usr/local/bin/ea-php82 /home/username/public_html/cli/joomla.php cache:clean
 ```

Většina správců úloh *cron* umožňuje zadat e-mailovou adresu, na kterou bude odeslán
výstup cronu. Pokud nechcete, aby byla zpráva odeslána, přidejte k příkazu ` > /dev/null 2>&1`.

Verze PHP používaná na příkazovém řádku se často liší od verze používané
pro poskytování webu. Může být nekompatibilní s Joomlou. Proto použijte úplnou
cestu k verzi PHP, kterou chcete použít, namísto samotného `php`.

*Přeložil openai.com*