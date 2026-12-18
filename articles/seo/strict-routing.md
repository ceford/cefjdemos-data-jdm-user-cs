<!--
{
    "source": "https://docs.joomla.org/J5.x:Improving_SEO_with_Strict_Routing_and_SEF_URLs",
    "title": "P\u0159\u00edsn\u00e9 sm\u011brov\u00e1n\u00ed SEO",
    "description": " ",
    "author": ""
}
-->

## Úvod

Volba Přísné směrování, představená v Joomla 5.2, zlepšuje SEO výkon platformy tím, že umožňuje přísnější pravidla směrování pomocí přepínače v pluginu *System - SEF*. Pomáhá eliminovat duplicitní obsah vynucením konzistentnějších URL adres a přesměrováním duplicit na správnou URL adresu pomocí přesměrování 301.

![nastavení pluginu system sef](../../../cs/images/seo/strict-routing/01-seo-system-sef-plugin.png)

### Vynucování přípon

V současnosti Joomla umožňuje přístup k URL adresám s příponou i bez ní, pokud je tato volba povolena v možnostech *Globální konfigurace*.

Volba **Vynutit příponu přesměrováním** v pluginu *System - SEF* vynucuje konzistentní chování přípon. Pokud je povolena, přesměruje požadavky GET na URL adresu s příponou, pokud v ní přípona chybí. Přesměruje také URL adresy s parametrem dotazu ve formátu na čistší URL adresu a v případě potřeby nahradí příponu parametrem formátu.

Očekává se, že se tato funkce stane výchozím chováním v Joomla 6.0, kde bude možnost jejího povolení či zakázání odstraněna a tato funkce bude integrována do základního systému směrování. Prozatím tato volba umožňuje uživatelům otestovat chování na živých systémech a v případě vzniku nepředvídaných problémů ji během přechodného období z Joomla 5.1 na 6.0 zakázat.

## Jak získat přístup

Povolení přísného směrování pro SEO:

1. Na *Domovském panelu* vyberte položku **Pluginy**.
1. Vyhledejte a otevřete plugin **System - SEF**.
2. Nastavte možnost **Přísné směrování** na *Ano*, čímž povolíte přísnější zpracování URL adres.
3. Nastavte možnost **Vynutit příponu přesměrováním** na Ano nebo Ne podle toho, zda chcete vynucovat přípony URL adres.

Po povolení bude Joomla automaticky přesměrovávat duplicitní URL adresy na správnou adresu pomocí přesměrování 301, čímž zlepší SEO konsolidací obsahu pod jednu autoritativní URL adresu.

## Další poznámky

Tato funkce je navržena jako přípravný krok pro další vylepšení SEO a při nových instalacích Joomla 5.2 je automaticky povolena. Vytváří základ pro budoucí vylepšení systému směrování Joomla. 
*Přeloženo openai.com*