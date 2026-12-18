<!--
{
    "source": "https://docs.joomla.org/J6.x:Article_Access_Restriction",
    "title": "\u010cl\u00e1nek: Omezen\u00ed p\u0159\u00edstupu",
    "description": " ",
    "author": ""
}
-->

## Úvod

Existuje několik důvodů pro omezení přístupu k článkům na webovém
stránce. Některý obsah může být soukromý pro konkrétní uživatele, například
členy výboru. Nebo může web obsahovat komerční obsah placený za zobrazení.
Joomla poskytuje výkonný systém seznamů řízení přístupu (ACL) pro omezení
přístupu. Je popsán v samostatném článku o [řízení přístupu](jdocmanual?article=user/users/access-control)
v části Uživatelská příručka tohoto manuálu.

Tento článek popisuje implementaci omezení přístupu ve formuláři
*Článek: Upravit*.

## Omezení podle úrovně přístupu

Joomla poskytuje úrovně přístupu uvedené na následujícím snímku obrazovky:

![Úrovně přístupu uživatelů](../../../cs/images/articles/article-access-restriction/01-article-access-user-groups.png)

Úrovně přístupu se zobrazují na kartě *Obsah* ve formuláři
*Článek: Upravit*.

- **Veřejné** Lze zobrazit všemi – přihlášenými i nepřihlášenými uživateli.
- **Host** Tato úroveň přístupu omezuje přístup na uživatele, kteří **NEJSOU**
  přihlášeni.
- **Registrovaní** Tato úroveň omezuje přístup na uživatele, kteří jsou
  přihlášeni. Článek s nastavením *Přístup* na *Registrovaní* bude před
  zobrazením článku vyžadovat přihlášení na webu.
- **Speciální** Tato úroveň omezuje přístup na uživatele, kteří jsou přihlášeni
  a patří do konkrétní uživatelské skupiny jiné než Registrovaní. Kromě toho je
  možné rozlišovat obsah, ke kterému mají přístup někteří přihlášení uživatelé,
  ale jiní nikoli. Typickým příkladem může být web, kde je pro přístup
  k dalšímu obsahu vyžadováno předplatné.
- **Super uživatelé** Nastavení této úrovně znamená, že k článku může
  přistupovat pouze super uživatel. To může být použito pro články týkající se
  správy webu.

Upozorňujeme, že tento seznam se týká **zobrazování** neboli oprávnění
zobrazovat obsah. Můžete vytvořit další úrovně přístupu a uživatelské skupiny
a přizpůsobit, kdo co uvidí.

## Částečné omezení pomocí odkazu Číst dále

Někdy můžete chtít omezit přístup k článku, ale umožnit neomezený přístup
k ukázce článku. Jde o běžný způsob implementace placeného přístupu
ke komerčnímu obsahu. Postup:

- V seznamu *Články* vyhledejte článek, jehož přístup chcete částečně omezit,
  a otevřete jej pro úpravy.
- Za první odstavec vložte *Zalomení stránky*. Nástroj Zalomení stránky se
  nachází poblíž dolní části seznamu *Obsah CMS* ve formuláři pro úpravu článku
  v editoru TinyMCE.
- Nastavte úroveň *Přístupu* článku na *Registrovaní*.
- Na panelu nástrojů vyberte **Uložit a zavřít**.

### Individuální omezení přístupu k článkům

Otevřete položku nabídky *Blog kategorie* nebo *Vybrané články*, kde se článek
zobrazí.

- Na kartě **Možnosti** nastavte **Neoprávněné odkazy** na **Ano**. Nachází se
  v dolní části seznamu možností.
- Na panelu nástrojů vyberte **Uložit a zavřít**.

### Globální omezení přístupu k článkům

* Nastavte příslušné kategorie na úroveň zobrazení *Veřejné*, jinak položky
  nabídky nebudou viditelné uživatelům, kteří nejsou přihlášeni.
* Nastavte články v příslušných kategoriích na úroveň zobrazení Registrovaní.
  To lze provést výběrem článků a použitím tlačítka *Dávkové zpracování*.
* Přejděte na **Obsah → Články → Možnosti**
* Na kartě Články nastavte **Neoprávněné odkazy** na **Ano**. Pokud je nastaveno
  Ano, odkazy na registrovaný obsah se zobrazí, i když nejste přihlášeni.
  K přístupu k úplné položce se budete muset přihlásit.

**Poznámka:** Text v článku bez zalomení *Číst dále* je považován celý za
úvodní text. Pokud máte článek, který má být omezen pouze na registrované
uživatele, ale neobsahuje odkaz Číst dále, bude celý článek viditelný všem
uživatelům. Proto do článku přidejte odkaz Číst dále!

*Přeložil openai.com*