<!--
{
    "source": "https://docs.joomla.org/Managing_404_Errors",
    "title": "Spr\u00e1va chyb 404",
    "description": " ",
    "author": ""
}
-->

## Proč záleží na chybách 404 Nenalezeno

Nejčastějším problémem webů, které mají potíže s umístěním ve
vyhledávačích, je počet chyb „nenalezeno“ – běžně označovaných jako
chyby *404*, protože právě tento stavový kód se vrací, pokud stránku
nelze najít.

Nejprve je třeba říct, že pro chyby 404 existují legitimní důvody – například
pokud máte stránku události, která již proběhla, nebo služby, kterou již
neposkytujete. V těchto případech bude stránka nakonec odstraněna z
indexu vyhledávačů a přestane být spojována s vaším webem.

Problém nastává, pokud máte mnoho chyb 404 – například když zrušíte
kategorii, která obsahovala stovky článků. Z pohledu vyhledávače to pro
jeho návštěvníky není příliš dobrá zkušenost, protože se dostanou na váš
web a informace, o které jim vyhledávač řekl, že tam jsou, tam nejsou.
Proto není dobré mít na webu příliš mnoho chyb 404.

## Google Search Central

Prvním krokem je zjistit, kolik jich máte – to lze provést pomocí
služby [Search Central](https://developers.google.com/search) společnosti
Google. Jedná se o bezplatnou sadu nástrojů, která vám umožní analyzovat
váš web a rychle odhalit problémy, chyby a potíže. Doporučuje se
zaregistrovat v Search Central každý web, který spravujete, abyste byli
v případě problémů informováni.

Když navštívíte Search Central, najdete zde část, která zobrazuje chyby
URL ve výsledcích vyhledávání – zobrazí se vám seznam chyb 404, které
Google na vašem webu našel, a graf znázorňující, jak se jejich počet v
čase měnil. Pokud graf začne stoupat, zjistěte, proč stránky, které byly
na vašem webu, nyní nelze najít.

Pokud šlo o dočasný problém na vašem webu, můžete chyby označit jako
opravené.

![nástroje pro webmastery](../../../en/images/performance/managing-404-errors/01-404-discovery.png)

## Oprava problémů

Samotné odhalení je pouze jednou částí procesu. Jakmile objevíte
problematické adresy URL, něco s nimi udělejte (pokud je třeba je
opravit!) – buď stránku přesměrujte na jinou stránku webu, obnovte
původní stránku, nebo zjistěte, co chybu 404 způsobilo.

Pokud potřebujete stránku přesměrovat, můžete pomocí pluginu System -
Redirect shromažďovat chybějící stránky a pomocí komponenty System /
Redirects přesměrovat chybějící stránky na existující stránky.

## Monitorování problémů

Pokud chcete sledovat provoz s chybami 404, nejlepším způsobem, jak to
provést v Analytics, je podívat se, co se stane, když dojde k chybě 404. Ve
většině případů se název stránky změní na 404 – můžeme tedy vytvořit
vlastní segment, který odfiltruje provoz s názvem 404 a řekne vám, jaká
je vstupní stránka. To by vám mělo umožnit sledovat a aktivně spravovat
chyby 404 a zajistit, aby návštěvníci vašeho webu nekončili na nefunkčních
odkazech.

![upozornění Analytics na provoz s chybami 404](../../../en/images/performance/managing-404-errors/02-404-analytics-alerts.png)

![upozornění Analytics s přehledem publika](../../../en/images/performance/managing-404-errors/03-404-analytics-alerts-2.png)

Google také v Analytics umožňuje nastavit upozornění. Upozornění vám
umožní dostat e-mail, když dojde k určitým událostem. V tomto případě
můžeme nastavit upozornění, které nás informuje, pokud se počet chyb 404
během týdne zvýší o více než 5 % – což může znamenat, že máme problém s
webem, který je třeba prošetřit.

Je to skvělý způsob, jak mít přehled o situaci, i když jste se nepřihlásili
a nepodívali se na svůj řídicí panel!

![e-mail s upozorněním Analytics](../../../en/images/performance/managing-404-errors/04-404-analytics-alerts-email.png)

## Monitorování chyb pomocí řídicího panelu

Nainstalovat můžete také řídicí panel s názvem *Data Integrity
Dashboard*, který zobrazuje informace o chybách 404 spolu s dalšími
metrikami, které by vás mohly zajímat. Stačí vyhledat *Data Integrity
Dashboard* v galerii Google Analytics a vybrat profil, pod kterým jej
chcete nainstalovat.

![integrita dat](../../../en/images/performance/managing-404-errors/05-404-data-integrity.png)

*Přeložil openai.com*

