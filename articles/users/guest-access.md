<!--
{
    "source": "https://docs.joomla.org/J4.x:Guest_Access",
    "title": "P\u0159\u00edstup pro hosty",
    "description": " ",
    "author": ""
}
-->

## Úrovně přístupu

Návštěvníci webu mohou zobrazovat položky, jako jsou články, moduly a položky nabídky,
protože těmto položkám je ve výchozím nastavení přiřazena úroveň přístupu Veřejné.
Tato úroveň přístupu také umožňuje přihlášeným uživatelům zobrazovat stejné
položky obsahu. Existují však situace, kdy není vhodné, aby přihlášený uživatel
položku obsahu zobrazoval. Například položku nabídky Přihlášení by měli vidět
uživatelé, kteří nejsou přihlášeni, ale neměli by ji vidět uživatelé, kteří
přihlášeni jsou. K tomu slouží úroveň přístupu Host. Přihlášení uživatelé by
místo toho měli vidět položku nabídky Odhlášení. Takovým položkám je třeba
přiřadit úroveň přístupu Registrovaní.

V některých případech je také vhodné omezit přístup k článku nebo
modulu na uživatele, kteří nejsou přihlášeni, nebo na uživatele, kteří jsou přihlášeni.

## Přístup pro hosty

Použití úrovně přístupu Host lze znázornit na položce nabídky Přihlášení:

- V nabídce Administrátor vyberte **Nabídky → Hlavní nabídka → +**.
  Pro nové položky použijte libovolnou nabídku.
- Ve formuláři **Nabídky: Nová položka** zadejte do pole
  **Název** vhodný název, například **Přihlášení**.
- V poli **Typ položky nabídky** použijte tlačítko **Vybrat** pro otevření
  vyskakovacího dialogového okna Typ položky nabídky.
- V seznamu **Typ položky nabídky** vyberte sekci Uživatelé a vyberte položku
  **Přihlašovací formulář**.
- Zpět ve formuláři **Nabídky: Nová položka** nastavte pole **Přístup** na
  **Host**.
- Uložte
- Volitelně vyberte seznam Řazení a vyberte položku, **za**
  kterou chcete, aby se položka Přihlášení zobrazila.

![formulář nabídky Přihlášení s omezením na přístup hosta](../../../cs/images/users/guest-access/01-guest-access-menu-login.png)

- Uložte a zavřete.
- Zobrazte web. Ověřte, že položka nabídky Přihlášení funguje. Ověřte, že
  po přihlášení zmizí.

## Přístup pro registrované

Použití úrovně přístupu Registrovaní lze znázornit na položce nabídky
Odhlášení:

- V nabídce Administrátor vyberte **Nabídky → Hlavní nabídka → +**.
  Pro nové položky použijte libovolnou nabídku.
- Ve formuláři **Nabídky: Nová položka** zadejte do pole
  **Název** vhodný název, například **Odhlášení**.
- V poli **Typ položky nabídky** použijte tlačítko **Vybrat** pro otevření
  vyskakovacího dialogového okna Typ položky nabídky.
- V seznamu **Typ položky nabídky** vyberte sekci Uživatelé a vyberte položku
  **Odhlášení**.
- Zpět ve formuláři **Nabídky: Nová položka** nastavte pole **Přístup** na
  **Registrovaní**.
- Uložte
- Volitelně vyberte rozbalovací seznam Řazení a vyberte položku, **za**
  kterou chcete, aby se položka Přihlášení zobrazila.

![formulář nabídky Odhlášení s omezením na přístup registrovaných](../../../cs/images/users/guest-access/02-guest-access-menu-logout.png)

- Uložte a zavřete.
- Zobrazte web. Ověřte, že položka nabídky Odhlášení funguje. Ověřte, že
  po odhlášení zmizí.

*Přeloženo společností openai.com*