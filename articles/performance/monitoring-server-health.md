<!--
{
    "source": "https://docs.joomla.org/Monitoring_Server_Health",
    "title": "Monitorov\u00e1n\u00ed stavu serveru",
    "description": " ",
    "author": ""
}
-->

I když máte fantasticky optimalizovaný web, pokud server, na kterém je hostován, nepodává dobrý výkon, návštěvníkům se nebude dobře načítat. Proto se doporučuje, i pokud používáte sdílený hosting, využít jeden z mnoha systémů, které umožňují sledovat dostupnost, dobu odezvy a v ideálním případě vás upozorní v případě problémů.
[Pingdom](https://www.pingdom.com/) nabízí bezplatnou zkušební verzi, která to umožňuje pro jeden web – ideální pro sledování vašeho webu.

## Monitorování stavu serveru v Google Analytics

Dobu odezvy serveru můžete také zobrazit v Google Analytics a sledovat ji v průběhu času. V tomto případě můžeme vidět několik výrazných nárůstů doby odezvy (což by znamenalo, že se weby na serveru načítají pomalu) a také několik výrazných zlepšení, která by vedla ke zkrácení doby načítání. Pokud se podíváte na graf v průběhu času, měli byste být schopni spojit některé výkyvy s událostmi, ke kterým došlo – například v tomto případě s přechodem na rychlejší hostingové prostředí, napadením typu Denial of Service, vysokým zatížením způsobeným celebritou sdílející web hostovaný na serveru a snížením zatížení poté, co byli klienti s vysokým využitím přesunuti na vlastní hostingové servery.

![Časy načítání stránek Sitespeed](../../../en/images/performance/monitoring-server-health/01-monitoring-site-speed.png)

Tato data je také možné zobrazit s překryvnou mapou – ta vám ukáže, které země mají problémy s dobou načítání stránek.

![Časy načítání stránek Sitespeed](../../../en/images/performance/monitoring-server-health/02-monitoring-site-speed-by-country.png)

Tento typ přehledu může být užitečný při identifikaci rozvíjejících se problémů, pokud však spravujete vlastní servery, měli byste požádat o pomoc správce serveru, který je může řešit pomocí systému vytvořeného k tomuto účelu, například open source balíčku [Nagios](https://www.nagios.org/).

## Panel výkonu webu

Stejně jako u ostatních metrik je k dispozici také předpřipravený panel výkonu webu, který můžete přidat do svého účtu Analytics a získat tak všechny klíčové informace. Do těchto panelů můžete také přidávat widgety a upravovat je tak, aby se zobrazovaly ve formátu, který vám vyhovuje. Nejsou neměnné.

![Panel výkonu webu](../../../en/images/performance/monitoring-server-health/03-performance-dashboard.png)

*Přeloženo webem openai.com*

