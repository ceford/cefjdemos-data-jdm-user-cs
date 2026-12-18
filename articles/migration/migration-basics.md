<!--
{
    "source": "https://docs.joomla.org/jdocmanual?manual=user&heading=migration&filename=migration-basics.md",
    "title": "Z\u00e1klady migrace",
    "description": " ",
    "author": ""
}
-->

## Terminologie

Dokumenty Joomla! používají různé termíny pro označení změny ze starší verze
na novější:

* **Migrace nebo mini-migrace** je termín obvykle používaný pro změnu ze
starší na novější *hlavní* verzi, někdy přes několik mezilehlých *hlavních*
verzí.
* **Upgrade** je termín obvykle používaný pro změnu z jedné nedávné verze na
následující verzi v řadě *vedlejších* verzí.
* **Aktualizace** je termín obvykle používaný pro proces upgradu pomocí
komponenty Joomla Update. Je to slovo zobrazované v rozhraní administrátora
v Joomla! 3, 4 a 5. Od nynějška bude v tomto článku používán termín
*aktualizace*.

Také je dobré vědět, že Joomla dodržuje standard sémantického verzování.
Stručně řečeno, u čísla verze MAJOR.MINOR.PATCH, například 5.1.0:

* **HLAVNÍ** verze umožňuje narušení zpětné kompatibility.
* **VEDLEJŠÍ** verze umožňuje přidání dalších funkcí při zachování zpětné
kompatibility v rámci hlavní verze.
* Verze **PATCH** umožňuje opravy chyb se zachováním zpětné kompatibility.

Mohou existovat další přípony, například *alpha*, *beta* nebo *rc*, ale nikoli
u stabilních vydání určených pro produkční weby.

## Důvody k aktualizaci

Důvodů k aktualizaci je mnoho a jsou různé:

* **Zabezpečení** Ačkoli je Joomla! považována za velmi bezpečný CMS, občas
jsou objeveny a opraveny zranitelnosti ve vedlejších nebo opravných vydáních.
* **Změny hostingu** Joomla používá skriptovací jazyk *PHP* a databázový server,
například *MySQL*, *MariaDB* nebo *PostGres*. Tyto technologie procházejí
změnami a hostingové služby s nimi musí držet krok. Může se tedy stát, že
starší verze Joomly přestane fungovat nebo nebude fungovat správně, pokud
změníte hostingovou službu.
* **Změny vzhledu** Možná chcete, aby vaše stránky vypadaly lépe, lépe
fungovaly na mobilních zařízeních a dosahovaly lepšího hodnocení ve
vyhledávačích. Možná také musíte splňovat zákonné požadavky na
*přístupnost*.
* **Funkce** Možná chcete používat rozšíření Joomly, které poskytuje nějakou
funkci, již základní rozšíření Joomly nenabízejí. Výběr může být omezen vaší
aktuální hlavní verzí.

## Záloha před aktualizací

**Tohle je opravdu důležité!** I když jste již provedli několik mezilehlých
aktualizací, během procesu aktualizace se může něco pokazit. To může způsobit
nefunkčnost vašich stránek. Standardní rada poskytovaná na fórech zní:
obnovte poslední zálohu, zjistěte, proč aktualizace selhala, problém opravte
a poté to zkuste znovu.

**Akeeba Backup** je bezplatný nástroj dostupný v Joomla Extensions Directory
(JED), ke kterému máte přímý přístup prostřednictvím nabídky Systém /
Instalovat rozšíření / Instalovat z webu. Stažení a instalace zabere jen minutu
nebo dvě. Nástroj analyzuje váš systém a pomocí průvodce konfigurací nastaví
profil. Poté vytvoří zálohu, kterou si můžete stáhnout pro bezpečné uložení.

## Vlastní posouzení

Před provedením aktualizace *hlavní* nebo *vedlejší* verze musíte posoudit
kompatibilitu svého systému a stávajících rozšíření třetích stran s cílovou
verzí Joomly. Je dobré vytvořit si seznam nainstalovaných rozšíření třetích
stran. V Joomle 4 a 5 obsahuje seznam *Systém / Rozšíření / Spravovat* filtr
pro výběr **Rozšíření mimo jádro**. V Joomle 3 tento filtr není k dispozici.

Můžete také použít **Forum Post Assistant**. Jedná se o nástroj určený
k analýze webu a vytvoření sestavy vhodné pro zveřejnění na fórech Joomly,
aby odborníci z fóra mohli diagnostikovat problémy s vaším webem. Má však
soukromé uživatelské rozhraní, které vám poskytne veškeré informace o vašem
webu. Jeho seznamy rozšíření (komponenty atd.) uvádějí, která rozšíření jsou
*od třetích stran*.

Problémy, které vznikají během aktualizací, obvykle souvisejí s rozšířeními
třetích stran, která nejsou kódově kompatibilní s vaší cílovou verzí Joomly.
U každého rozšíření byste měli ověřit kompatibilitu a **odinstalovat** všechna,
o kterých je známo, že nejsou kompatibilní. Kompatibilní verze možná budete
moci nainstalovat později.

Jako **výchozí šablonu** byste měli nastavit jednu z výchozích šablon webu:

* Výchozí šablony Joomly! 1.5 jsou Rhuk_milkyway, JA Purity a Beez.
* Výchozí šablony Joomly! 2.5 jsou Atomic, Beez3 a Beez25.
* Výchozí šablony Joomly! 3 jsou Protostar a Beez3.
* Výchozí šablonou Joomly! 4 je pouze Cassiopeia.

## Lokální testování

Pokud je to jen trochu možné, je nejlepší nastavit si na notebooku nebo domácí
pracovní stanici lokální testovací prostředí a postup aktualizace si v něm
vyzkoušet. K naplnění testovacího webu můžete použít zálohu svého online webu.
Domácí prostředí musí být schopné spustit kopii vašeho ostrého webu a mít
odpovídající specifikace PHP a databáze pro provoz aktualizovaného webu.
Existuje samostatný článek popisující, jak nastavit domácí testovací prostředí.
<!--

## Další informace

Existuje řada článků popisujících konkrétní scénáře aktualizace, které nejsou
v této příručce zahrnuty, protože jsou zastaralé nebo se opakují.

* https://docs.joomla.org/Why_Migrate
* https://docs.joomla.org/Migration_Step_by_Step_Self_Assessment
* https://docs.joomla.org/J3.x:Updating_Joomla_(Install_Method
* https://docs.joomla.org/J3.x:Updating_Joomla_(Update_Method)
* https://docs.joomla.org/Planning_Migration_-_Joomla_1.5_to_4
* https://docs.joomla.org/Planning_for_Migration
* https://docs.joomla.org/Pre-Update_Check
* https://docs.joomla.org/Template_Considerations_During_Migration
* https://docs.joomla.org/J3.x:Update_fails_with_an_error_message
* https://docs.joomla.org/Converting_an_existing_website_to_a_Joomla!_website
* https://docs.joomla.org/Potential_backward_compatibility_issues_in_Joomla_4
->
*Přeložil openai.com*