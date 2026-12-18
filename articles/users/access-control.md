<!--
{
    "source": "https://docs.joomla.org/J4.x:Access_Control",
    "title": "\u0158\u00edzen\u00ed p\u0159\u00edstupu",
    "description": " ",
    "author": ""
}
-->

## Úvod

Joomla disponuje propracovaným mechanismem pro řízení toho, kdo může
zobrazovat a upravovat obsah na webu Joomla. Část **kdo** se nastavuje
v možnostech komponenty Uživatelé pomocí uživatelských skupin a úrovní
přístupu. Část **upravovat** se nastavuje v oprávněních akcí, a to buď v
nastavení globální konfigurace, v nastavení komponenty, nebo v nastavení
položky. Výchozí hodnoty nastavené v globálních oprávněních lze například
přepsat v oprávněních článků (všechny články) a oprávnění článků lze dále
přepsat v oprávněních jednotlivých článků.

## Uživatelské skupiny

Uživatelské skupiny slouží k rozdělení uživatelů webu do skupin s
různými odpovědnostmi. Členové uživatelské skupiny Autor mají například
oprávnění přihlásit se na web, vytvářet články a upravovat vlastní
články. Nic jiného! Členové skupiny Super Users odpovídají za všechny
aspekty správy a provozu webu. Joomla poskytuje devět výchozích
uživatelských skupin a v případě potřeby můžete vytvořit další.

![Seznam uživatelských skupin](../../../cs/images/users/access-control/01-access-control-users-groups-list.png)

Výchozí uživatelské skupiny jsou nastaveny ve vztazích nadřazenosti a
podřízenosti, aby se minimalizovalo duplikování oprávnění. Příklady
dědičnosti:

- Člen skupiny Registrovaní nemá oprávnění k přihlášení do administrace.
  Stejně tak ho nemají ani Editor nebo Vydavatel.
- Člen skupiny Autor má oprávnění k vytváření a úpravám vlastních
  položek. Totéž platí pro Editora a Vydavatele, ti však mají další
  oprávnění.

Podle potřeby můžete vytvořit nové uživatelské skupiny pro zvláštní
účely. Můžete například chtít vytvořit skupinu, která má oprávnění k
přihlášení do administrace, ale přístup je omezen na jedinou komponentu.
Příklad takové vlastní uživatelské skupiny najdete na konci tohoto
návodu.

## Úrovně přístupu

Pokaždé, když vytvoříte objekt, například článek, modul nebo položku
nabídky, uvidíte pole Přístup, obvykle v pravém sloupci formuláře pro
zadávání údajů. Jde o rozevírací seznam s možnostmi Veřejné, Host,
Registrovaní, Speciální a Super Users. Výchozí hodnotou je Veřejné.
Výchozí úrovně přístupu pro zobrazení jsou uvedeny na následujícím
snímku obrazovky:

![Úrovně přístupu uživatelů pro zobrazení](../../../cs/images/users/access-control/02-access-control-users-access-levels.png)

Příklady:

- Pokud vytvoříte modul webu a nastavíte Přístup na Registrovaní, uvidí
  ho pouze uživatelé, kteří jsou přihlášeni na webu.
- Pokud vytvoříte položku nabídky webu a nastavíte Přístup na Super Users,
  uvidí ji pouze přihlášení uživatelé ze skupiny Super Users.

## Oprávnění

Oprávnění globální konfigurace představují výchozí bod, od kterého mohou
nastavení oprávnění v komponentách nebo jednotlivých položkách dědit
hodnoty nebo je přepisovat. Snímek obrazovky:

![Oprávnění globální konfigurace](../../../cs/images/users/access-control/03-access-control-global-configuration-permissions.png)

Snímek obrazovky ukazuje, že členové skupiny Veřejné nemají oprávnění
provádět žádné akce. Pokud postupně vyberete jednotlivé skupiny, uvidíte,
jak se oprávnění mezi skupinami mění. Všimněte si, že Správce a
Administrátor mají povoleno přihlášení do administrace, zatímco Autor,
Editor a Vydavatel nikoli. Ti posledně jmenovaní jsou ve skutečnosti
role webu, nikoli role administrace.

Všechna oprávnění skupin dědí oprávnění ze skupiny Veřejné. Ta nemá
oprávnění k žádným akcím. Ve výchozím nastavení však lze položky ve
skupině Veřejné zobrazit, takže přiřazení oprávnění Veřejné k položce
umožní její zobrazení všem návštěvníkům webu bez ohledu na to, zda jsou
přihlášeni.

### Oprávnění článků

Akce v oprávněních článků se liší od akcí v oprávněních globální
konfigurace. Nejsou zde položky související s přihlášením a jsou zde
položky související s workflow. Jde o poměrně typický vzor: komponenta
bude mít oprávnění relevantní pro komponentu; položka komponenty
(například článek) bude mít oprávnění relevantní pro danou položku.

![Oprávnění obsahu](../../../cs/images/users/access-control/04-access-control-global-content-permissions.png)

### Oprávnění jednotlivého článku

Oprávnění jednotlivého článku obsahují pouze tři položky: Smazat,
Upravit a Upravit stav:

![Oprávnění jednotlivého článku](../../../cs/images/users/access-control/05-access-control-article-permissions.png)

## Příklad řízení přístupu: uživatel pro zvláštní účel

Předpokládejme, že potřebujete vytvořit uživatelskou skupinu pro
uživatele, kteří mají pouze jednu odpovědnost, v tomto příkladu
administrátora článků. Uživatelé v této skupině by měli mít oprávnění k
přihlášení do administrace, ale neměli by vidět nic jiného než položky
obsahu. Postup:

### Vytvoření nové uživatelské skupiny

- V nabídce administrace vyberte **Uživatelé → Skupiny**.
- Na panelu nástrojů vyberte tlačítko `Nová`.
- Vyplňte pole Název skupiny: Administrátor článků
- Nadřazená skupina musí být Veřejné – nemá žádná oprávnění.

![Formulář nové uživatelské skupiny](../../../cs/images/users/access-control/06-access-control-new-group.png)

### Přiřazení ke skupině Special

- V nabídce administrátora vyberte **Uživatelé → Úrovně přístupu**.
- Vyberte položku **Special**.
- Ve formuláři **Uživatelé: Upravit úroveň přístupu pro zobrazení** zaškrtněte políčko Správce článků.
- Uložte a zavřete.

![Výběr přístupu pro skupinu](../../../cs/images/users/access-control/07-access-control-select-access-for-group.png)

### Oprávnění globální konfigurace

- V nabídce administrátora vyberte
  **Úvodní panel → Globální konfigurace**.
- Vyberte kartu **Oprávnění**.
- Vyberte skupinu **Správce článků**.
- Nastavte **Přihlášení administrátora** na Povoleno.
- Uložte a zavřete.

![Výběr přístupu pro skupinu](../../../cs/images/users/access-control/08-access-control-article-administrator-global-permissions.png)

### Oprávnění možností článků

- V nabídce administrátora vyberte **Obsah → Články**.
- Na panelu nástrojů vyberte tlačítko `Možnosti`.
- Vyberte kartu **Oprávnění**.
- Vyberte skupinu **Správce článků**.
- Nastavte všechny položky kromě prvních dvou (Konfigurovat ACL a možnosti a
  Pouze konfigurovat možnosti) na Povoleno.
- Uložte a zavřete.

![Výběr přístupu pro skupinu](../../../cs/images/users/access-control/09-access-control-article-administrator-content-permissions.png)

### Vytvoření nebo úprava uživatele

- Vytvořte nového uživatele nebo upravte existujícího uživatele, který není přiřazen k žádné skupině.
- Na kartě **Přiřazené skupiny uživatele** ve formuláři úprav uživatele vyberte **Správce článků**.
- Uložte a zavřete.
- Přihlaste se jako uživatel pouze ve skupině Správce článků. Nabídka by měla zobrazovat pouze položky související s články:

![Výběr přístupu pro skupinu](../../../cs/images/users/access-control/10-access-control-article-administrator-home-dashboard.png)

*Přeložil openai.com*