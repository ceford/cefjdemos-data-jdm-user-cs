<!--
{
    "source": "https://docs.joomla.org/Changing_user_groups",
    "title": "Zm\u011bna skupin u\u017eivatele",
    "description": " ",
    "author": ""
}
-->

## Dědičnost skupin

Seznamy skupin používají vzor dědičnosti. Uživatel ve skupině Autor například
dědí všechna oprávnění skupiny Registrovaný a získává některá další
oprávnění. Podobně uživatel ve skupině Editor dědí všechna oprávnění
skupiny Autor a získává některá další oprávnění. Skupiny backendu
dědí nejvyšší úroveň oprávnění ve frontendu.

Z tohoto důvodu stačí pro jednotlivého uživatele vybrat pouze jednu skupinu –
skupinu s nejvyššími oprávněními.

## Postup

Skupinu uživatele můžete změnit následujícím postupem. Abyste mohli měnit
skupiny uživatelů, musíte se přihlásit jako administrátor nebo superuživatel.
Administrátor také nemůže sebe ani ostatní povýšit na superuživatele.

1.  Na *domovském panelu* vyberte položku **Uživatelé**. Nebo...
2.  V nabídce *Uživatelé* vyberte položku **Uživatelé** a poté **Spravovat**.
3.  V seznamu uživatelů najděte požadovaného uživatele. Můžete vyhledávat podle jména,
    uživatelského jména, e-mailu nebo předpony id:.
4.  Vyberte jméno uživatele, kterého chcete upravit.
5.  Vyberte kartu *Přiřazené skupiny uživatele*.
6.  Vyberte všechny skupiny, do kterých má uživatel patřit.
7.  Vyberte možnost *Uložit*.

## Seznam řízení přístupu (ACL) pro Joomla

Následující seznam uvádí seznam řízení přístupu
(ACL) pro Joomla. Je uvedena skupina uživatele a odrážky níže
popisují oprávnění spojená s touto skupinou.

### Skupiny frontendu

#### Host

- Oprávnění skupiny Veřejnost
- Zobrazení veřejného webu a veřejných článků

#### Registrovaný

- Oprávnění skupiny Host
- Zobrazení registrovaných článků
- Žádný přístup k položkám omezeným na skupinu Host

#### Autor

- Oprávnění skupiny Registrovaný
- Vytváření nových článků
- Úprava článků, které vlastní
- Zobrazení zvláštního obsahu

#### Editor

- Oprávnění skupiny Autor
- Úprava všech článků včetně nepublikovaných

#### Vydavatel

- Oprávnění skupiny Editor
- Publikování článků

### Skupiny backendu

Tyto skupiny umožňují přihlášení do administrace prostřednictvím
adresy */administrator*.

#### Správce

- Oprávnění skupiny Vydavatel
- Přístup do backendu administrace

#### Administrátor

- Oprávnění skupiny Správce
- Vytváření nových uživatelů
- Instalace rozšíření

#### Superuživatel

- Oprávnění administrátora
- Změna šablony webu
- Změna globální konfigurace

*Přeloženo webem openai.com*