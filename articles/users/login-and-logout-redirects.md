<!--
{
    "source": "https://docs.joomla.org/J4.x:Login_and_Logout_Redirects",
    "title": "P\u0159esm\u011brov\u00e1n\u00ed po p\u0159ihl\u00e1\u0161en\u00ed a odhl\u00e1\u0161en\u00ed",
    "description": " ",
    "author": ""
}
-->

## Výchozí nastavení

Přihlášení a odhlášení nabízí možnosti výběru stránky, na kterou se má
po úspěšném provedení akce přesměrovat. Existují výchozí nastavení, ale
nemusí být pro váš web vhodná. Například formulář pro přihlášení ve
výchozím nastavení vede na stránku uživatelského profilu. Pokud není
žádný dobrý důvod zobrazovat profilovou stránku při každém přihlášení,
může to být únavné.

Tento článek popisuje možnosti přesměrování dostupné po úspěšném
přihlášení nebo odhlášení.

## Modul přihlášení

Výchozí chování modulu přihlášení je po přihlášení a odhlášení zůstat
na stejné stránce. Jediným problémem tohoto chování je, že uživatel,
který se odhlásí z omezené stránky, bude znovu vyzván k přihlášení.
Pokud je to nepohodlné, snadným řešením je v nastavení modulu v poli
Stránka pro přesměrování po odhlášení vybrat domovskou stránku.

![formulář nabídky odhlášení s omezením na registrovaný přístup](../../../cs/images/users/login-and-logout-redirects/01-login-redirects-login-form.png)

Tip: Můžete použít dva moduly přihlášení. Jeden s přístupem **Host** s
názvem **Přihlášení**. Druhý s přístupem **Registrovaní** s názvem
**Odhlášení**.

## Položka nabídky přihlášení

Typ položky nabídky přihlášení lze použít pro přihlášení i odhlášení.
Pokud se používá pro oba účely, měl by mít název, například
Přihlášení/odhlášení. Pokud vám to připadá nepraktické, můžete použít
samostatné položky nabídky pro přihlášení a odhlášení.

Typ položky nabídky Přihlášení umožňuje zvolit typ přesměrování po
přihlášení: podle položky nabídky nebo podle interní URL. Ve výchozím
nastavení je vybrána položka nabídky, ale není nastavena, a přihlášení
vede na stránku uživatelského profilu. Můžete vybrat položku nabídky
nebo zadat URL stránky. Můžete například vytvořit stránku se stavem
systému s vlastním ručně vytvořeným sdělením dne.

![formulář nabídky odhlášení s omezením na registrovaný přístup](../../../cs/images/users/login-and-logout-redirects/02-login-redirects-login-menu-options.png)

Výchozím chováním po odhlášení je přesměrování na domovskou stránku
webu. Můžete přesměrovat na něco jiného, například na zprávu na
rozloučenou propojenou položkou nabídky nebo interní URL.

## Položka nabídky odhlášení

Položka nabídky odhlášení je jednoduchá. Ve výchozím nastavení se po
odhlášení zůstává na stejné stránce. Pokud se to ukáže jako
nepohodlné, vyberte domovskou stránku webu.

![formulář nabídky odhlášení s omezením na registrovaný přístup](../../../cs/images/users/login-and-logout-redirects/03-login-redirects-logout-menu-options.png)

*Přeložil openai.com*

