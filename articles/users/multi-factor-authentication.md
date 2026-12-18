<!--
{
    "source": "https://docs.joomla.org/J4.x:Multi-factor_Authentication",
    "title": "V\u00edcefaktorov\u00e9 ov\u011b\u0159ov\u00e1n\u00ed",
    "description": " ",
    "author": ""
}
-->

## Úvod

Systém vícefaktorového ověřování Joomla! je založen na Akeeba
Loginguard a velká část této dokumentace byla vytvořena
se svolením společnosti Akeeba.

## Co to dělá?

Přidává několik volitelných metod dvoufázového ověření pro přihlášení
do Joomla!. Po přihlášení pouze pomocí uživatelského jména a hesla budete
požádáni o zadání druhého kroku ověření, například kódu
vygenerovaného aplikací Google Authenticator. Dokud nezadáte správné
ověření druhého kroku, nebudete mít přístup k žádným stránkám webu.
Vždy budete přesměrováni na stránku „zachyceného přihlášení“. Je to
podobné tomu, co dělá Google, když se pokusíte přihlásit do služby GMail.

To se liší od původní metody dvoufaktorového ověřování Joomla!,
která vyžadovala zadání druhého ověřovacího faktoru (např. kódu
vygenerovaného aplikací Google Authenticator) společně s uživatelským jménem
a heslem.

Výhody dvoufázového ověření jsou:

- Pro uživatele je méně matoucí. Pole „Tajný klíč“, které uživatele
  mate, již není potřeba.
- Může fungovat s metodami přihlášení bez hesla, jako je sociální přihlášení (např.
  Facebook), zabezpečený hardwarový token, SSO (jednotné přihlášení) atd.
  Upřesnění: Dvoufázové ověření lze nakonfigurovat tak, aby bylo vyžadováno
  po přihlášení uživatele pomocí metody přihlášení bez hesla. Neimplementuje
  metody přihlášení bez hesla.
- Poskytuje lepší kontrolu přístupu. Možnosti uživatele můžete nastavit na
  Vyžadovat nebo Zakázat vícefaktorové ověřování podle uživatelské skupiny.
- Umožňuje alternativní metody ověřování v rámci jednoho účtu. Na svém
  účtu můžete mít několik metod ověřování. Můžete například nastavit
  aplikaci Google Authenticator a klíč YubiKey.
- Podporuje metody, které nevyžadují zadání kódu. Například
  hardwarové klíče FIDO2, biometrické ověření atd. Tyto metody musí
  komunikovat s prohlížečem a/nebo operačním systémem prostřednictvím nativních rozhraní HTML5.
- Podporuje metody, které vyžadují interakci uživatele. Například
  odeslání kódu prostřednictvím push zprávy, SMS nebo e-mailu. Tyto
  metody vyžadují znát, který uživatel je ověřován, ještě před odesláním
  ověřovacího kódu uživateli.
- Je zdarma. Na rozdíl od služeb třetích stran poskytujících
  vícefaktorové ověřování nemusíte za každý web nebo uživatele používající
  dvoufázové ověření platit počáteční zřizovací poplatek ani měsíční či roční
  poplatek za údržbu. Tento software je zdarma.

## Jak to funguje

Na svůj web se přihlásíte běžným způsobem, například zadáním uživatelského jména
a hesla. Je důležité si uvědomit, že v této fázi nemusíte zadávat
přihlašovací údaje pro ověření druhého kroku.

Systém zjistí, že jste nyní přihlášeni, ale neprovedli jste
ověření druhého kroku. Uloží URL, kterou jste měli zobrazit,
a okamžitě vás přesměruje na stránku zachyceného přihlášení. Jakýkoli pokus
přejít na jinou stránku způsobí zobrazení této stránky.

Moduly na vašem webu mohou obsahovat důvěrné informace. Pro zajištění
důvěrnosti jsou moduly při vykreslování nuceně deaktivovány. To znamená,
že na stránce nebude vykreslena žádná pozice modulu. Nezapomeňte na to,
pokud si všimnete, že na stránce zachyceného přihlášení chybí záhlaví nebo
jiné klíčové oblasti vzhledu vašeho webu.

Upozorňujeme, že pluginy naopak deaktivovány NEJSOU. Je tomu tak jednak
proto, že Joomla po jejich načtení velmi ztěžuje odstranění konkrétních pluginů,
a jednak proto, že většina pluginů zajišťuje na vašem webu kritické funkce.

Po provedení ověření druhého kroku se v relaci uživatele nastaví příznak,
který označuje, že máte plné oprávnění k používání webu.
Kromě toho budete přesměrováni na URL, kterou systém uložil bezprostředně poté,
co jste se původně přihlásili.

## Dvoufaktorové ověřování oproti přihlašování pomocí WebAuthn

Přihlašování pomocí WebAuthn je nejbezpečnější možnost. Poskytujete pouze
uživatelské jméno, které je považováno za veřejnou, neprivilegovanou
informaci. Web vytvoří kryptografickou výzvu, kterou prohlížeč podepíše
pomocí zabezpečeného hardwaru — externího zabezpečeného hardwarového
tokenu nebo modulu Trusted Platform Module / Secure Enclave vašeho
zařízení — a odešle ji zpět serveru. Server ověří podpis. Toto ověření
využívá kryptografii veřejného klíče, přičemž web ukládá pouze veřejný
klíč. Díky tomu je přihlášení prakticky odolné proti phishingu a
mimořádně bezpečné. Pokud jej používáte, nepotřebujete druhý
ověřovací faktor — pokud jej však opravdu chcete, můžete pro něj
použít také WebAuthn.

Pomineme-li použití federovaných metod přihlašování (například přihlášení
pomocí účtu na sociální síti, služby Single Sign-On, serveru LDAP atd.),
konvenční přihlášení pomocí uživatelského jména a hesla není ani zdaleka
tak bezpečné jako přihlášení pomocí WebAuthn. Zadané uživatelské jméno a
heslo lze zachytit, odcizit nebo uhodnout. Proto je velmi problematické
důvěřovat pouze uživatelskému jménu a heslu.

Při vícefaktorovém ověřování poskytujete pouze své uživatelské jméno a
heslo. Úspěšný phishingový útok by získal pouze tento první
ověřovací faktor, nikoli však váš druhý ověřovací faktor. Po úspěšném
přihlášení se zobrazí blokovací stránka. Na webu nemůžete dělat
nic dalšího, dokud neposkytnete svůj druhý faktor. Protože se zadání
druhého faktoru zobrazuje na vlastní stránce, může být interaktivní
(např. WebAuthn), asynchronní (např. přijetí jednorázového hesla
prostřednictvím e-mailu, textové zprávy nebo push notifikace) nebo
iniciované uživatelem (např. TOTP nebo OTP kód YubiKey). Ještě lepší
je, že uživatel může mít na svém účtu povoleno více metod druhého
faktoru, aby se zabránilo náhodnému zablokování přístupu k webu. Můžete
například používat WebAuthn s externím zabezpečeným hardwarovým
tokenem jako svůj primární, nejbezpečnější druhý faktor. Také můžete
mít nastavený běžný TOTP pro případ, že token ztratíte nebo si jej
zapomenete vzít s sebou. Některé metody druhého faktoru umožňují více
instancí; například můžete mít více autentikátorů WebAuthn, takže můžete
používat vestavěný autentikátor v počítači s Windows, iPhonu a tabletu
Android, aniž byste si při každém odchodu od pracovního stolu museli
pamatovat hardwarový token a adaptéry.

Shrňme si to. Od nejbezpečnější po nejméně bezpečnou možnost jsou:

- WebAuthn jako primární metoda přihlášení s následným
  vícefaktorovým ověřováním.
- WebAuthn jako jediná metoda přihlášení.
- Uživatelské jméno a heslo jako primární metoda přihlášení s následným
  vícefaktorovým ověřováním.
- Pouze uživatelské jméno a heslo jako jediná metoda přihlášení.

## Zásuvné moduly

Každý z faktorů vícefaktorového ověřování je implementován pomocí
zásuvných modulů. Podle potřeby je lze povolit nebo zakázat. A když se
objeví nové metody, lze přidat nové zásuvné moduly. Zásuvné moduly
dodávané s jádrem Joomla zahrnují:

- **Ověřovací kód**: šestimístné ověřovací kódy generované
  autentikátorovou aplikací (Google Authenticator, Authy, LastPass
  Authenticator atd.), správcem hesel (1Password, BitWarden, Keeper,
  KeePassXC, Strongbox atd.) nebo v některých případech jejich
  prohlížečem.
- **YubiKey**: Umožňuje uživatelům vašeho webu používat vícefaktorové
  ověřování pomocí zabezpečeného hardwarového tokenu YubiKey. Uživatelé
  potřebují vlastní YubiKey, který je k dispozici na adrese
  www.yubico.com.
- **Webové ověřování**: podporují jej všechny moderní prohlížeče. Většina
  prohlížečů nabízí ověřování specifické pro zařízení, chráněné heslem
  a/nebo biometrickými údaji (snímač otisků prstů, sken obličeje, ...).
- **Ověřovací kód e-mailem**: Používejte časově omezené šestimístné
  bezpečnostní kódy zasílané e-mailem. Výchozí nastavení jsou 2 minuty.
- **Pevný kód**: je určen k testování a demonstraci a ve výchozím
  nastavení je zakázán. Na produkčním webu by neměl být povolen.

Upozorňujeme, že pro zpracování přihlášení pomocí tlačítka Webové
ověřování v přihlašovacím formuláři existuje samostatný zásuvný modul
**System - WebAuthn Passwordless Login**.

## Možnosti uživatelů

Formulář Uživatelé: Možnosti obsahuje formulář Vícefaktorové ověřování,
ve kterém lze nastavit, jak vícefaktorové ověřování v Joomla funguje.
Informace o jednotlivých možnostech zobrazíte výběrem tlačítka
Přepnout vloženou nápovědu.

![formulář vícefaktorového ověřování v možnostech uživatelů](../../../cs/images/users/multi-factor-authentication/01-users-configuration-mfa.png)

## Uživatelský profil

Formulář Správce / Uživatelé: Upravit profil obsahuje samostatné karty
pro Přihlášení WebAuthn a Vícefaktorové ověřování, ale druhá z nich je
viditelná pouze vlastníkovi účtu. Tuto kartu nevidí u jiných uživatelů
ani superuživatelé.

Formulář Web / Upravit váš profil obsahuje karty formuláře backendu
rozložené jednu nad druhou, což může být matoucí, protože Webové
ověřování se zobrazuje dvakrát: poprvé pro přihlášení bez hesla a podruhé
pro Vícefaktorové ověřování. Následující ilustrace zobrazuje část formuláře
Vícefaktorového ověřování po vytvoření metody. Tím se funkce automaticky
nastaví na Povoleno a zobrazí se možnost vytvořit Záložní kódy.

![zobrazení formuláře vícefaktorového ověřování uživatele na webu](../../../cs/images/users/multi-factor-authentication/02-multi-factor-authentication-site-profile.png)

Jak již bylo uvedeno výše, můžete každou z možností vyzkoušet výběrem
tlačítka + Přidat ..., ale pokud se rozhodnete nepokračovat, v následujícím
formuláři vyberte možnost Zrušit.

*Přeložil openai.com*