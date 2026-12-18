<!--
{
    "source": "https://docs.joomla.org/Enabling_the_Login_Form_module",
    "title": "P\u0159ihla\u0161ovac\u00ed formul\u00e1\u0159",
    "description": " ",
    "author": ""
}
-->

## Způsoby přihlášení na web

Existují dva způsoby, jak umožnit registrovaným uživatelům přihlášení do
frontendu webu. Ve skupině položek nabídky Uživatelé se nachází položka nabídky
**Přihlašovací formulář**. Její oprávnění *Přístup* musí být nastavena na
*Host*. Je potřeba také druhá položka nabídky **Odhlášení** s oprávněními
*Přístup* nastavenými na *Registrovaní*.

Alternativou je modul **Přihlašovací formulář**. V nové instalaci Joomla je ve
výchozím nastavení nainstalován v pozici *sidebar-right*. Tento modul lze
přesunout na jinou pozici, zrušit jeho zveřejnění, přesunout do koše a odstranit.
Poslední uvedené akce se týkají instance modulu, nikoli kódu modulu. Můžete tedy
vytvořit nový modul *Přihlašovací formulář* nebo vytvořit jeho duplikát, například
pro použití v různých šablonách. Modul Přihlašovací formulář po přihlášení změní
své zobrazení a zobrazí tlačítko *Odhlášení*.

## Modul přihlašovacího formuláře

Postup zveřejnění nezveřejněného přihlašovacího formuláře:

*  V nabídce administrátora vyberte **Obsah → Moduly webu**.
*  Vyhledejte modul **Přihlašovací formulář**.
*  Pokud je ikona **Stav** zelená fajfka uvnitř kruhu, je již povolen. Pokud je
   ikona stavu šedý křížek, je momentálně zakázán. Výběrem ikony modul povolíte.
* Pokud modul *Přihlašovací formulář* není v seznamu, nastavte možnosti filtru,
  pole *- Vybrat stav -* na *Vše* nebo *V koši* a zjistěte, zda byl přesunut do
  koše. Pokud ano, lze jej zveřejnit výběrem ikony koše.
* Pokud modul Přihlašovací formulář chybí, vytvořte nový.

Postup vytvoření nového nebo druhého přihlašovacího formuláře:

*  V nabídce administrátora vyberte **Obsah → Moduly webu**.
* Na panelu nástrojů vyberte tlačítko **Nový**.
* V seznamu modulů vyberte položku **Přihlášení**.
* Vyplňte formulář pro zadávání údajů *Moduly: Přihlášení*.
  - Zadejte jedinečný název.
  - Vyberte pozici šablony nebo vytvořte pojmenovanou pozici pro použití
    v článku.
  - Vyplňte ostatní pole podle potřeby.
* **Uložit a zavřít**
* Otestujte, zda se modul správně zobrazuje ve frontendu webu.

## Přiřazení modulu přihlašovacího formuláře vybraným webovým stránkám

Modul přihlašovacího formuláře můžete zobrazit na jedné nebo více stránkách
přiřazením k vybraným položkám nabídky. To se provádí pomocí polí ve skupině
Přiřazení nabídky na obrazovce úprav modulu:

- Vyberte kartu **Přiřazení nabídky**.
- Seznam **Přiřazení modulu** má čtyři možnosti:
  - **Na všech stránkách**: Modul přihlašovacího formuláře se zobrazí na všech
    stránkách.
  - **Na žádných stránkách**: Modul přihlašovacího formuláře se nezobrazí na
    žádné stránce.
  - **Pouze na vybraných stránkách**: Zobrazí se seznam všech nabídek a položek
    nabídky na vašem webu. Modul přihlašovacího formuláře se zobrazí na stránkách
    vybraných v tomto seznamu.
  - **Na všech stránkách kromě vybraných**: Přihlašovací formulář se zobrazí na
    všech nevybraných stránkách.
- **Výběr nabídky**: Zobrazuje seznam všech nabídek a položek nabídky, ze kterého
  lze vybrat jednu nebo více položek. Toto pole se používá pouze v případě, že
  je pole **Nabídky** nastaveno na **Vybrat položku(y) nabídky ze seznamu**.

![přiřazení nabídky modulu](../../../cs/images/modules/enabling-the-login-form-module/01-modules-login-menu-assignment.png)

## Přizpůsobení modulu přihlašovacího formuláře

Pokud chcete změnit vzhled modulu Přihlášení, můžete přidat styly, ať už styly
Bootstrapu, nebo vlastní styly definované v souboru user.css vaší šablony.
Styly přidejte na kartě **Pokročilé** ve formuláři úprav Moduly: Přihlášení.

Pokud chcete změnit informace zobrazené v přihlašovacím formuláři, můžete vytvořit
přepsání šablony. Další podrobnosti najdete v části
[Přepsání šablon](jdocmanual?article=user/templates/template-overrides).

*Přeložil openai.com*