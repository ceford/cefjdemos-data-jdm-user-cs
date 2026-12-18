<!--
{
    "source": "https://docs.joomla.org/jdocmanual?manual=user&heading=news&filename=news-feeds.md",
    "title": "Informa\u010dn\u00ed kan\u00e1ly",
    "description": " ",
    "author": ""
}
-->

## Úvod do informačních kanálů

Kdysi bylo běžnou praxí, že jedna webová stránka zobrazovala na stránce nebo
panelu položky zpráv ze vzdálených webových stránek. Prohlížeče dokonce měly
vestavěné čtečky zpráv, které to umožňovaly. Časy se mění a hlavní prohlížeče
již tuto možnost nenabízejí. Existují také nové metody sdílení obsahu webu,
zejména prostřednictvím sociálních sítí.

Metoda sdílení zpráv se nazývá *Really Simple Syndication*, obvykle zkracovaná
na **RSS**, a stále má své místo při propagaci webových stránek. Následující
snímek obrazovky zobrazuje aplikaci *NetNewsWire*, bezplatnou open source čtečku
RSS pro Mac. Pro jiné platformy jsou k dispozici další čtečky RSS. Ilustrace
zobrazuje vybraný kanál RSS **Oznámení Joomla!**. Je uvedeno deset oznámení
s názvem a krátkým popisem. Vybrané oznámení se zobrazuje celé v pravém sloupci.

![Kanál RSS s oznámeními Joomla](../../../en/images/news-feeds/news-feeds/01-news-netnewswire-display.png)

Představte si, co by jeden nebo více kanálů RSS mohlo udělat pro vaše webové stránky!

## Nastavení informačního kanálu

Vaše webové stránky mají informační kanály nastavené ihned po instalaci. Nově
nainstalovaný web Joomla 5 má v horní části zdrojového kódu domovské stránky
tyto dva řádky:

```
<link href="/j51/index.php?format=feed&amp;type=rss" rel="alternate" type="application/rss+xml" title="Home">
<link href="/j51/index.php?format=feed&amp;type=atom" rel="alternate" type="application/atom+xml" title="Home">
```

Tyto řádky umožňují automatizovaným systémům používat kanály RSS nebo Atom.
Atom je novější a mírně odlišná specifikace pro syndikaci zpráv. Tyto řádky
budou přítomny na všech stránkách **Vybrané** a stránkách typu **Blog
kategorie**, ale ne na většině ostatních typů stránek. Pokud chcete, můžete
zahrnutí těchto kanálů RSS zakázat.

## Přepnutí odkazu na kanál RSS

Globální nastavení odkazu na kanál RSS se nachází na kartě **Integrace**
stránky Články: Možnosti. Nastavte jej podle potřeby na *Zobrazit* nebo
*Skrýt*. Výchozí hodnota je **Zobrazit**.

Globální nastavení lze přepsat u položky nabídky blogu kategorie. Opět vyberte
kartu *Integrace* a nastavte *Odkaz na kanál RSS* na *Zobrazit* nebo *Skrýt*.

Kanál RSS nelze skrýt na domovské stránce s vybranými články (chyba?)!

## Modul syndikovaných kanálů

Existuje základní modul, který můžete umístit na stránky Vybrané nebo Blog
kategorie a poskytnout tak odkaz na syndikaci. Vyplňte pole na kartě Modulu.
Většina z nich má vhodné výchozí hodnoty. Pokud ponecháte pole Štítek prázdné,
použije se výchozí anglický štítek *Položky kanálu*. Na kartě *Přiřazení
nabídky* vyberte **Na všech stránkách**. Modul se zobrazí pouze na stránkách
Vybrané a Blog kategorie.

![Zadání údajů syndikovaných kanálů](../../../cs/images/news-feeds/news-feeds/02-news-syndication-feeds-form.png)

Nezapomeňte modul přiřadit k *Pozici* a nastavit jej jako *Publikovaný*.

V zobrazení stránky webu modul zobrazí odkaz. Není určen ke kliknutí, pokud
nemáte nakonfigurovanou místní čtečku zpráv. Odkaz je třeba zkopírovat pro
použití ve čtečce zpráv na jiném webu nebo v aplikaci čtečky zpráv.

![Zobrazení syndikovaných kanálů](../../../cs/images/news-feeds/news-feeds/03-news-syndication-feeds-display.png)

Všimněte si, že odkaz se týká položek na dané stránce. Pokud tedy váš web
obsahuje několik stránek typu blog kategorie, budete mít několik různých
kanálů RSS.

*Přeložil openai.com*

