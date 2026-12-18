<!--
{
    "source": "https://docs.joomla.org/J4.x:Adding_a_Custom_Administrator_Menu",
    "title": "Vlastn\u00ed nab\u00eddka administr\u00e1tora",
    "description": " ",
    "author": ""
}
-->

## Úvod

Předpokládejme, že máte uživatele, kterému chcete na svých webových
stránkách povolit provádění pouze jedné úlohy. Uvažujme organizaci, která
má pobočky po celém světě a jedinou úlohou, kterou může každá pobočka
provádět, je umisťovat lokality na mapu pro zobrazení na stránkách.
Komponentou pro tuto úlohu je Ffmap, ta zde však nebude popisována, s
výjimkou příslušných položek nabídky administrátora.

K provedení tohoto úkolu potřebujete vytvořit vlastní uživatelskou
skupinu, přiřadit uživatele do této skupiny a vytvořit vlastní nabídku,
kterou bude tento uživatel používat.

## Vytvoření uživatelské skupiny

- V nabídce administrátora vyberte **Uživatelé → Uživatelé → Skupiny**.
- Na panelu nástrojů vyberte tlačítko **Nový**.
  - Zadejte **Název *skupiny,* ** v tomto případě *Pobočka*.
  - Jako nadřazenou skupinu vyberte **Veřejná**. To je důležité – nechcete
    dědit oprávnění z jiné skupiny.
- Na panelu nástrojů vyberte **Uložit a zavřít**.

## Nastavení globálních oprávnění skupiny

- Na hlavním panelu vyberte **Globální konfigurace**.
- Vyberte kartu **Oprávnění**.
- Vyberte položku **Pobočka**.
- Nastavte **Přihlášení do administrace** na **Povoleno**.
- Na panelu nástrojů vyberte **Uložit a zavřít**.

V této fázi se každý uživatel přiřazený do uživatelské skupiny Pobočka
bude moci přihlásit do rozhraní administrace a uvidí hlavní panel. Mohou
být viditelné moduly hlavního panelu, protože jejich úroveň přístupu byla
nastavena na Veřejné, například: Přihlášení uživatelé, Oblíbené články a
Nedávno přidané články. Nejlepší je nastavit přístup k těmto modulům na
Speciální. Uživatel neuvidí žádné položky nabídky.

## Nastavení oprávnění komponenty pro skupinu

Buď:

- V nabídce administrátora vyberte komponentu **Ffmap**.
- Na panelu nástrojů vyberte tlačítko **Možnosti** komponenty FFmap a
  otevřete její konfigurační obrazovku.

Nebo:

- Na hlavním panelu vyberte **Globální konfigurace**.
- Ze seznamu komponent vyberte Ffmap.

Poté:

- Vyberte kartu **Oprávnění** a následně položku **Pobočka**.
- Nastavte možnosti Přístup do administračního rozhraní, Vytvořit,
  Smazat, Upravit, Upravit stav, Upravit vlastní a Upravit hodnotu
  vlastního pole na **Povoleno**.
- Na panelu nástrojů vyberte **Uložit a zavřít**.

## Vytvoření nové nabídky administrátora

- V nabídce administrátora vyberte **Nabídky → Správa**.
- Z rozevíracího seznamu Web/Administrace vyberte **Administrace**.
- Na panelu nástrojů vyberte tlačítko **Nový**.
- Zadejte název nabídky, například **Nabídka pobočky**, a jedinečný
  identifikátor, například **branch-menu**.
- Na panelu nástrojů vyberte **Uložit a zavřít**.

## Vytvoření modulu pro nabídku

V seznamu nabídek vyberte u záznamu Nabídka pobočky tlačítko **Propojené
moduly**.

- Zadejte název modulu, například **Nabídka pobočky**.
- Vyberte Nabídka k zobrazení: **Nabídka pobočky**.
- Nastavte Kontrolovat nabídku na **Ne**, jinak se zobrazí varovná
  hlášení o chybějících funkcích administrace.
- Vyberte pozici: **menu**.

## Vytvoření kontejneru nabídky komponent

- V seznamu nabídek vyberte u nabídky Nabídka pobočky ikonu Položky
  nabídky. Tím se otevře seznam položek, který je v této fázi prázdný.
- Na panelu nástrojů vyberte tlačítko **Nový**.
- Zadejte název položky nabídky: **Komponenty pobočky**.
- Vyberte typ položky nabídky **Vybrat tlačítko**.
  - V modálním dialogu přejděte dolů k položce **Systémové odkazy** a
    rozbalte panel.
  - Vyberte typ položky **Kontejner nabídky komponent**.
- Ve formuláři konfigurace nabídky vyberte **Nezobrazovat nic**, čímž
  skryjete všechny položky nabídky komponent (červeně).
- Přejděte dolů k položkám Ffmap a kliknutím na tlačítka Skrýt je změňte
  na Zobrazit (zeleně).
- Na panelu nástrojů vyberte **Uložit a zavřít**.

## Snímek obrazovky

![výběr komponent vlastní nabídky administrátora](../../../en/images/menus/adding-a-custom-administrator-menu/01-menus-custom-administrator-menu.png)

## Výsledek

Vytvořte si pro otestování uživatele ve skupině Pobočka. Přihlaste se do
rozhraní administrace jako tento uživatel a zobrazte výsledek:

![výsledek vlastní nabídky administrátora](../../../en/images/menus/adding-a-custom-administrator-menu/02-menus-custom-administrator-menu-result.png)

## Poznámky

Pokud později přidáte další komponentu, bude přidána do kontejneru nabídky
komponent a ve výchozím nastavení bude viditelná. Budete se muset vrátit
k položce nabídky administrátora a nastavit nový obsah na Skrýt.

Pokud je komponenta nastavena tak, aby zahrnovala položky nabídky v každém
ze seznamových zobrazení administrace, pomocí zahrnutí souborů
default.xml, můžete přidat položky nabídky přímo do vlastní nabídky a
vyhnout se použití kontejneru nabídky komponent.

Nabídka Komponenty pobočky zůstane součástí nabídky administrátora –
nevyhnutelná duplicita!

*Přeložil openai.com*

