<!--
{
    "source": "https://docs.joomla.org/J4.x:User_Registration",
    "title": "Registrace u\u017eivatel\u016f",
    "description": " ",
    "author": ""
}
-->

## Zásady registrace

Na webu Joomla se registrovaní uživatelé mohou přihlásit a zobrazit obsah
nebo s ním pracovat způsobem, který neregistrovaní uživatelé nemohou. Přihlášení
na web a přihlášení do administrace jsou řešena odděleně, přestože existuje
nastavení globální konfigurace, které umožňuje jejich sloučení. Některé weby
mají malý počet uživatelů vytvořených administrátorem. Jiné weby mají tolik
uživatelů, že se musí sami registrovat a aktivovat své účty. Způsob registrace
uživatelů na vašem webu se konfiguruje ve formuláři
*Uživatelé: Možnosti*.

## Povolení vlastní registrace

Vlastní registrace uživatelů je ve výchozím nastavení zakázána. Každého nového
uživatele musí vytvořit manažer nebo administrátor. Vlastní registraci lze
povolit několika jednoduchými změnami ve formuláři *Uživatelé: Možnosti*.

- V nabídce administrace vyberte **Uživatelé → Správa**.
- Na panelu nástrojů vyberte tlačítko *Možnosti*.
- Nastavte **Povolit registraci uživatelů** na **Ano**.
- **Skupina pro registraci nových uživatelů** by měla být **- Registrovaní -**,
  pokud neexistuje dobrý důvod nastavit jinou skupinu.
- **Aktivace nového uživatelského účtu** by měla být **Uživatel** nebo
  **Administrátor**.
  - Uživatel: Uživatel obdrží e-mail s aktivačním odkazem. Účet bude aktivován,
    když uživatel na aktivační odkaz klikne.
  - Administrátor: Uživatel obdrží e-mail s aktivačním odkazem. Když uživatel
    na tento odkaz klikne, administrátor webu obdrží upozornění e-mailem.
    Administrátor webu pak musí uživatelský účet aktivovat.

![Karta možností konfigurace uživatele](../../../cs/images/users/user-registration/01-users-configuration-user-options.png)

- **Uložit a zavřít**
- Přidejte modul *Přihlášení*. Nebo
- Přidejte položku nabídky *Uživatelé: Přihlašovací formulář* a položku nabídky
  *Uživatelé: Odhlášení*.

## Zakázání vlastní registrace

- Nastavte **Povolit registraci uživatelů** na **Ne**.

## Přidání nového uživatele

Pokud není povolena vlastní registrace, musí každého nového uživatele vytvořit
administrátor. Postupujte takto:

- Vyberte ikonu **Uživatelé +** v panelu Web na domovském ovládacím panelu. Nebo
- V nabídce administrace vyberte **Uživatelé → Správa +**.
- Vyplňte formulář **Podrobnosti nového uživatele**. Většina polí má
  vhodné výchozí hodnoty.

![Stránka pro zadání údajů nového uživatele](../../../cs/images/users/user-registration/02-users-new-user.png)

- Vyberte kartu **Přiřazené skupiny uživatelů** a zaškrtněte políčko u
  požadované skupiny uživatelů. Skupina Registrovaní je ve výchozím nastavení
  zaškrtnuta.
- **Uložit a zavřít**.
- V seznamu uživatelů ověřte, že je nový uživatelský účet povolený (zelené
  zaškrtnutí ve sloupcích Povolený).

## Zablokování uživatele

Nejlepším způsobem, jak řešit problémového uživatele, je deaktivovat
uživatelský účet, nikoli jej odstranit. Toto opatření lze použít k pozastavení
uživatele a v případě, že uživatel slíbí, že se polepší, jej lze vrátit zpět.
Odstranění účtu by přerušilo veškeré vazby na obsah vytvořený uživatelem,
například autorství článků, a mohlo by uživateli umožnit znovu se zaregistrovat
se stejnou e-mailovou adresou.

Chcete-li uživatele zablokovat:

- V nabídce administrace vyberte **Uživatelé → Správa**.
- Najděte uživatele v seznamu *Uživatelé*. V případě potřeby použijte textový
  filtr.
- Vyberte ikonu Povolený se zeleným zaškrtnutím vedle jména uživatele. Po
  najetí kurzorem se zobrazí štítek **Blokovat**.

![Stránka pro zadání údajů nového uživatele](../../../cs/images/users/user-registration/03-users-hover-block.png)

- Vyberte ikonu *Povolený*. Stránka se znovu načte a ikona Povolený se zobrazí
  jako šedý křížek.

## Odblokování uživatele

Jednoduše:

- Přepněte ikonu *Povolený* zpět na zelené zaškrtnutí.

*Přeložil openai.com*