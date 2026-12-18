<!--
{
    "source": "https://docs.joomla.org/J4.x:Site_Offline",
    "title": "Web offline",
    "description": " ",
    "author": ""
}
-->

## Pouze uživatelé webu

Mohou nastat situace, kdy potřebujete svůj web Joomla! na krátkou dobu
znepřístupnit návštěvníkům. K tomuto účelu slouží jednoduché konfigurační
nastavení **Web offline**, které lze podle potřeby změnit z **Ne** na
**Ano**. Je-li nastaveno na *Ano*, všichni návštěvníci webu uvidí stránku
s oznámením o offline režimu a přihlašovacím formulářem. Výchozí formulář
offline režimu lze přizpůsobit obrázkem:

![Obrazovka webu offline](../../../cs/images/configuration/site-offline/01-site-offline.png)

Nastavení Web offline se nevztahuje na rozhraní administrátora
a uživatelé, kteří se mohou přihlásit do administrace, se mohou i nadále
přihlašovat do uživatelské části webu. Přihlášení do uživatelské části je
odepřeno pouze uživatelům ve skupinách Registrovaní, Autor, Editor
a Vydavatel.

## Přepnutí do offline režimu

- V nabídce administrátora vyberte **Domovská stránka → Globální konfigurace**.
- Na kartě **Web** nastavte přepínač **Web offline** na **Ano**.
- Poté můžete zvolit jednu z možností:
  - **Použít vlastní zprávu**, což je text v poli Vlastní zpráva. Nebo...
  - **Výchozí zpráva jazyka webu**, což je v angličtině **This site is down for
    maintenance. Please check back again soon.** nebo ekvivalentní zpráva
    ve zvoleném jazyce webu. Tato možnost také umožňuje vybrat obrázek. Nebo...
  - **Skrýt**, aby se nezobrazovala žádná zpráva.
- Na panelu nástrojů vyberte **Uložit a zavřít**.
- Proveďte potřebnou údržbu.
- Vraťte se do formuláře Globální konfigurace.
- Nastavte přepínač Web offline na **Ne**.
- Na panelu nástrojů vyberte **Uložit a zavřít**.

## Všichni uživatelé

Přístup na svůj web můžete omezit ochranou adresáře Joomla heslem.
Na web budou mít přístup pouze uživatelé, kteří znají uživatelské jméno
a heslo pro přístup k adresáři. Takových uživatelů můžete nastavit více.
V ovládacím panelu hostingu cPanel:

- Přihlaste se ke svému účtu cPanel.
- V části Soubory vyberte **Ochrana adresářů**.
- Pokud se kořen vašeho webu nachází v podadresáři adresáře public_html:
  - Vyberte adresář public_html.
- U adresáře obsahujícího váš web vyberte tlačítko **Upravit**
  (public_html, pokud se váš web nachází v kořenu webu).
- Zaškrtněte políčko **Chránit tento adresář heslem.**
- Zadejte název chráněného adresáře: výchozí název může být
  dostačující.
- Vyberte tlačítko **Uložit**.
- Zobrazí se stránka s oznámením o úspěšném dokončení a odkazem Zpět,
  který vyberte.
- Vytvořte uživatele pro přístup k chráněnému adresáři.
- Zadejte uživatelské jméno.
- Zadejte heslo a zopakujte ho (zapamatujte si ho nebo si ho zapište).
- Vyberte **Uložit**.

Nyní ověřte, zda adresář při přístupu přes web vyžaduje heslo. Když
navštívíte svůj web, budete vyzváni k zadání uživatelského jména a hesla
pro přístup k adresáři. Mohou se zcela lišit od vašeho uživatelského jména
a hesla Joomla.

Odebrání ochrany adresáře heslem:

- Přihlaste se ke svému účtu cPanel.
- V části Soubory vyberte **Ochrana adresářů**.
- Pokud se kořen vašeho webu nachází v podadresáři adresáře public_html:
  - Vyberte adresář public_html.
- U adresáře obsahujícího váš web vyberte tlačítko **Upravit**
  (public_html, pokud se váš web nachází v kořenu webu). Nyní se pod
  nadpisem Soukromý zobrazí symbol zámku a hodnota Ano.
- **Zrušte zaškrtnutí** políčka **Chránit tento adresář heslem.**
- Vyberte tlačítko **Uložit**.

Chcete-li ověřit, že byla ochrana heslem odstraněna, použijte k přístupu
na svůj web jiný prohlížeč nebo zavřete a znovu otevřete stávající prohlížeč
a poté na svůj web přejděte znovu.

*Přeložil openai.com*