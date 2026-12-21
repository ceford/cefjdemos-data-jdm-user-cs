<!--
{
    "source": "https://guide.joomla.org/user-guide/configuration/sending-email-using-oauth-2-0",
    "title": "Odes\u00edl\u00e1n\u00ed e-mail\u016f pomoc\u00ed OAuth 2.0",
    "description": " ",
    "author": ""
}
-->

Od verze 6.2 Joomla podporuje ověřování OAuth 2.0 pro připojení SMTP.

Místo ukládání hesla účtu SMTP Joomla autorizuje přístup prostřednictvím poskytovatele pošty. Poskytovatel vrátí dlouhodobý **obnovovací token**, který může Joomla později použít k vyžádání krátkodobých **přístupových tokenů** pro ověřování SMTP.

Základní průběh je následující:

    Joomla
      ↓
    Autorizační stránka poskytovatele OAuth
      ↓
    Uživatel se přihlásí a udělí přístup
      ↓
    Poskytovatel přesměruje zpět do Joomly
      ↓
    Joomla obdrží autorizační kód
      ↓
    Joomla vymění kód za tokeny
      ↓
    Obnovovací token je uložen
      ↓
    Při vyžádání ověření SMTP se vytvoří přístupové tokeny

Heslo SMTP se proto pro ověřování OAuth 2.0 nepoužívá.

## Než začnete

Nastavení se skládá z několika kroků.

1.  Vytvořte nebo zaregistrujte aplikaci OAuth u svého poskytovatele pošty.
2.  Nakonfigurujte povolený identifikátor URI pro přesměrování aplikace.
3.  Nakonfigurujte požadovaná oprávnění SMTP nebo obory OAuth.
4.  Vytvořte ID klienta a tajný klíč klienta.
5.  Pokud to poskytovatel vyžaduje, publikujte, nasaďte nebo aktivujte aplikaci OAuth.
6.  Počkejte, než se změny na straně poskytovatele rozšíří. V závislosti na poskytovateli a konfiguraci tenanta to může trvat přibližně až jednu hodinu.
7.  Zadejte nastavení OAuth v Joomle.
8.  Uložte konfiguraci Joomly.
9.  Spusťte autorizaci OAuth z Joomly.
10.  Přihlaste se k účtu SMTP a udělte požadované oprávnění.
11.  Ověřte, že Joomla obdržela a uložila obnovovací token.
12.  Odešlete testovací e-mail.

Nepředpokládejte, že nově vytvořená nebo upravená aplikace OAuth je okamžitě použitelná. Změny konfigurace na straně poskytovatele mohou nějakou dobu trvat, než se projeví.

## Nastavení OAuth 2.0 v Joomle

Otevřete:

    Systém
    → Globální konfigurace
    → Server
    → Pošta

Vyberte:

    Odesílatel pošty: SMTP
    Ověřování SMTP: OAuth 2.0

Joomla poté zobrazí konfigurační pole OAuth 2.0.

### E-mailová adresa odesílatele

Nakonfigurovaná **e-mailová adresa odesílatele** by měla odpovídat schránce použité jako uživatelské jméno SMTP.

Příklad:

    E-mailová adresa odesílatele:
    user@example.com
    
    Uživatelské jméno SMTP:
    user@example.com

Při standardním nastavení SMTP OAuth 2.0 by se obě hodnoty měly vztahovat ke stejné schránce.

Použití jiné adresy odesílatele může vyžadovat další oprávnění na straně poskytovatele, například **Odesílat jako**, aliasy nebo delegovaná oprávnění ke schránce, a jinak může způsobit, že poskytovatel zprávu odmítne.

### Uživatelské jméno SMTP

Uživatelské jméno SMTP identifikuje schránku, kterou Joomla používá pro ověřování SMTP.

Obvykle jde o úplnou e-mailovou adresu:

    user@example.com

Účet autorizovaný během procesu OAuth by měl být obvykle stejný účet.

### ID klienta OAuth2

ID klienta identifikuje aplikaci OAuth zaregistrovanou u poskytovatele pošty.

Poskytovatel jej vygeneruje při vytvoření aplikace OAuth nebo klienta OAuth.

Příklad:

    aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee

ID klienta není tajné.

### Tajný klíč klienta OAuth2

Tajný klíč klienta ověřuje aplikaci OAuth Joomly u poskytovatele.

Poskytovatel jej vytvoří společně s aplikací OAuth nebo po jejím vytvoření.

Příklad:

    Tajný klíč klienta OAuth2:
    ••••••••••••••••

Tajný klíč klienta musí zůstat soukromý.

Neměl by být:

*   zveřejněn
*   uložen ve veřejném repozitáři
*   uveden v dokumentaci
*   sdílen mezi nesouvisejícími instalacemi Joomly, pokud záměrně nepoužívají stejnou aplikaci OAuth

### Obor OAuth2

Obor informuje poskytovatele, o která oprávnění Joomla žádá.

Obory jsou specifické pro jednotlivé poskytovatele.

U ověřování SMTP obor obvykle uděluje oprávnění k přístupu k poště uživatele nebo k jejímu odesílání.

Lze požádat o jeden nebo více oborů.

Pokud je vyžadováno více oborů, obvykle se oddělují mezerami:

    scope1 scope2 scope3

Přesná hodnota oboru závisí na poskytovateli pošty.

### Adresa URL autorizace OAuth2

Adresa URL autorizace je koncový bod poskytovatele, na kterém se uživatel přihlásí a udělí Joomle přístup.

Joomla přesměruje správce na tuto adresu URL při zahájení autorizace OAuth.

Poskytovatel poté:

1.  ověří uživatele
2.  zobrazí požadovaná oprávnění
3.  v případě potřeby požádá o souhlas
4.  přesměruje prohlížeč zpět do Joomly

Přesná adresa URL závisí na poskytovateli.

### Adresa URL tokenu OAuth2

Adresa URL tokenu je koncový bod poskytovatele, který Joomla používá k výměně přihlašovacích údajů OAuth.

Používá se ke dvěma důležitým operacím.

Nejprve po autorizaci:

    autorizační kód
        ↓
    koncový bod tokenu
        ↓
    přístupový token + obnovovací token

Později:

    obnovovací token
        ↓
    koncový bod tokenu
        ↓
    nový přístupový token

Správce s tímto koncovým bodem obvykle nikdy nepracuje přímo.

## URI přesměrování OAuth

Poskytovatelé OAuth vyžadují, aby byla u aplikace OAuth zaregistrována URL zpětného volání Joomla.

Pro Joomla je URL zpětného volání:

    https://www.example.com/administrator/index.php?option=com_config&task=mail.oauth2callback&format=raw

Nahraďte:

    https://www.example.com

skutečnou URL webu Joomla.

URI přesměrování nakonfigurované u poskytovatele se musí shodovat s URI, které Joomla odešle během autorizace.

Zkontrolujte zejména:

*   protokol
*   název hostitele
*   cestu
*   řetězec dotazu
*   cestu k administraci Joomla

Například:

    https://example.com/administrator/index.php?option=com_config&task=mail.oauth2callback&format=raw

a:

    https://www.example.com/administrator/index.php?option=com_config&task=mail.oauth2callback&format=raw

jsou různá URI přesměrování.

## Přehled Microsoftu 365

Pro typické nastavení Microsoftu 365 s jedním tenantem použijte:

    Hostitel SMTP:
    smtp.office365.com
    
    Port SMTP:
    587
    
    Zabezpečení SMTP:
    STARTTLS
    
    Ověřování SMTP:
    OAuth 2.0
    
    E-mailová adresa odesílatele:
    user@example.com
    
    Uživatelské jméno SMTP:
    user@example.com
    
    ID klienta OAuth2:
    <ID aplikace (klienta)>
    
    Tajný klíč klienta OAuth2:
    <Hodnota tajného klíče klienta>
    
    Obor OAuth2:
    https://outlook.office.com/SMTP.Send offline_access
    
    Autorizační URL OAuth2:
    https://login.microsoftonline.com/TENANT_ID/oauth2/v2.0/authorize
    
    URL tokenu OAuth2:
    https://login.microsoftonline.com/TENANT_ID/oauth2/v2.0/token

Zaregistrujte toto URI přesměrování v Microsoft Entra:

    https://www.example.com/administrator/index.php?option=com_config&task=mail.oauth2callback&format=raw

Také se ujistěte, že je pro poštovní schránku povoleno **Ověřování SMTP**.

Po změně aplikace, oprávnění nebo nastavení Exchange počítejte s tím, že propagace změn může trvat přibližně až jednu hodinu.

### Přehled Microsoftu 365

Nastavení Microsoftu se skládá z těchto kroků:

1.  Zaregistrujte aplikaci v Microsoft Entra.
2.  Nakonfigurujte URI přesměrování Joomla.
3.  Nakonfigurujte delegovaná oprávnění SMTP.
4.  Vytvořte tajný klíč klienta.
5.  Ujistěte se, že je pro poštovní schránku povoleno SMTP AUTH.
6.  V případě potřeby počkejte na propagaci změn konfigurace.
7.  Zadejte nastavení aplikace v Joomla.
8.  Autorizujte poštovní schránku prostřednictvím Joomla.

Změny registrací aplikací, oprávnění, souhlasu nebo nastavení Exchange se nemusí projevit okamžitě. V některých prostředích může propagace trvat přibližně až jednu hodinu.

### 1. Registrace aplikace

Otevřete centrum pro správu Microsoft Entra.

Přejděte na:

    Identity
    → Aplikace
    → Registrace aplikací
    → Nová registrace

Zadejte například tento název:

    Joomla SMTP OAuth

Pro instalaci Joomla používanou s jednou organizací Microsoftu 365 je obvykle vhodná registrace s jedním tenantem:

    Pouze účty v tomto organizačním adresáři

Po registraci si poznamenejte:

    ID aplikace (klienta)
    ID adresáře (tenanta)

Obě hodnoty jsou k dispozici na stránce Přehled aplikace.

### 2. Konfigurace URI přesměrování

Otevřete:

    Registrace aplikací
    → Joomla SMTP OAuth
    → Ověřování

Přidejte platformu:

    Web

Zaregistrujte URL zpětného volání Joomla:

    https://www.example.com/administrator/index.php?option=com_config&task=mail.oauth2callback&format=raw

Použijte skutečnou URL webu Joomla.

### 3. Konfigurace oprávnění SMTP

Joomla vyžaduje delegovaný přístup SMTP.

Oprávnění SMTP je:

    https://outlook.office.com/SMTP.Send

Joomla také vyžaduje obnovovací token, aby ověřování SMTP nadále fungovalo bez nutnosti dalšího přihlášení správce.

Obor Joomla proto musí obsahovat:

    offline_access

Konečný obor je:

    https://outlook.office.com/SMTP.Send offline_access

V závislosti na zásadách organizace Microsoft Entra může být vyžadován souhlas správce.

### 4. Vytvoření tajného klíče klienta

Přejděte na:

    Registrace aplikací
    → Joomla SMTP OAuth
    → Certifikáty a tajné klíče
    → Tajné klíče klienta
    → Nový tajný klíč

Vytvořte tajný klíč.

Microsoft zobrazí hodnoty, jako jsou:

    ID tajného klíče
    Hodnota

Joomla vyžaduje skutečnou:

    Hodnotu

Nezadávejte ID tajného klíče.

Tajný klíč okamžitě uložte, protože Microsoft může jeho hodnotu zobrazit pouze jednou.

### 5. Povolení SMTP AUTH

Samotná autorizace OAuth nestačí, pokud je pro poštovní schránku zakázáno SMTP AUTH.

V centru pro správu Microsoftu 365 zkontrolujte příslušného uživatele.

Přejděte přibližně na:

    Uživatelé
    → Aktivní uživatelé
    → Uživatel
    → Pošta
    → Správa e-mailových aplikací

Ujistěte se, že je povoleno:

    Ověřování SMTP

Nastavení:

celé organizace v Exchange Online nebo nastavení zabezpečení Microsoftu mohou SMTP AUTH také zakázat.

Pokud tok OAuth proběhne úspěšně, ale SMTP stále selhává, mělo by toto nastavení patřit mezi první věci, které ověříte.

Propagace změn nastavení Exchange nebo poštovní schránky může nějakou dobu trvat.

### 6. Konfigurace Joomla

Použijte:

    Hostitel SMTP:
    smtp.office365.com
    
    Port SMTP:
    587
    
    Zabezpečení SMTP:
    STARTTLS
    
    Ověřování SMTP:
    OAuth 2.0
    
    E-mailová adresa odesílatele:
    user@example.com
    
    Uživatelské jméno SMTP:
    user@example.com

**E-mailová adresa odesílatele** a **Uživatelské jméno SMTP** by se za normálních okolností měly shodovat.

Použití jiné adresy odesílatele může vyžadovat další oprávnění Microsoftu 365, například **Odesílat jako**.

#### ID klienta OAuth2 Microsoftu 365

Použijte:

    ID aplikace (klienta)

z aplikace Entra.

#### Tajný klíč klienta OAuth2 Microsoftu 365

Použijte **Hodnotu** tajného klíče klienta.

#### Rozsah OAuth2 Microsoftu 365

https://outlook.office.com/SMTP.Send offline_access

#### Autorizační adresa URL OAuth2 Microsoftu 365

Pro aplikaci s jedním tenantem:

    https://login.microsoftonline.com/TENANT_ID/oauth2/v2.0/authorize

Nahraďte `TENANT_ID` ID adresáře (tenanta).

#### Adresa URL tokenu OAuth2 Microsoftu 365

https://login.microsoftonline.com/TENANT_ID/oauth2/v2.0/token

Použijte stejné ID tenanta.

### 7. Autorizace účtu

Uložte konfiguraci Joomla.

Spusťte autorizaci OAuth.

Joomla přesměruje prohlížeč do Microsoftu.

Přihlaste se pomocí účtu nakonfigurovaného jako:

    Uživatelské jméno SMTP

Schvalte požadovaná oprávnění.

Microsoft přesměruje prohlížeč zpět do Joomla.

Joomla poté vymění autorizační kód za tokeny OAuth a uloží obnovovací token.

Joomla následně může získávat nové přístupové tokeny bez nutnosti interaktivního přihlášení.

## Přehled Google Gmail a Google Workspace

Pro Gmail nebo Google Workspace použijte:

    Hostitel SMTP:
    smtp.gmail.com
    
    Port SMTP:
    587
    
    Zabezpečení SMTP:
    STARTTLS
    
    Ověřování SMTP:
    OAuth 2.0
    
    E-mailová adresa odesílatele:
    user@example.com
    
    Uživatelské jméno SMTP:
    user@example.com
    
    ID klienta OAuth2:
    <ID klienta Google OAuth>
    
    Tajný klíč klienta OAuth2:
    <Tajný klíč klienta Google OAuth>
    
    Rozsah OAuth2:
    https://mail.google.com/
    
    Autorizační adresa URL OAuth2:
    https://accounts.google.com/o/oauth2/v2/auth
    
    Adresa URL tokenu OAuth2:
    https://oauth2.googleapis.com/token

Zaregistrujte tuto URI pro přesměrování u klienta Google OAuth:

    https://www.example.com/administrator/index.php?option=com_config&task=mail.oauth2callback&format=raw

Klient OAuth musí používat typ aplikace:

    Webová aplikace

V závislosti na cílové skupině, stavu publikování, konfiguraci testovacích uživatelů a požadovaných oborech může být nutné aplikaci OAuth publikovat nebo ji jinak zpřístupnit uživateli SMTP.

Po změně konfigurace aplikace OAuth počítejte s tím, že propagace změn může trvat přibližně jednu hodinu.

### Přehled Google

Nastavení Google se skládá z těchto kroků:

1.  Vytvoření nebo výběr projektu Google Cloud.
2.  Konfigurace platformy Google Auth Platform / souhlasu OAuth.
3.  Konfigurace požadovaného oboru Gmail.
4.  Vytvoření webového klienta OAuth.
5.  Konfigurace URI pro přesměrování Joomla.
6.  Publikování aplikace OAuth nebo její zpřístupnění určeným uživatelům.
7.  V případě potřeby vyčkání na propagaci změn konfigurace.
8.  Zadání informací o klientovi OAuth v Joomla.
9.  Autorizace účtu Gmail nebo Google Workspace.

Změny konfigurace Google OAuth, konfigurace souhlasu, oborů, konfigurace testovacích uživatelů nebo publikování aplikace se nemusí projevit okamžitě. V některých případech před vyhodnocením konfigurace jako nefunkční počkejte přibližně jednu hodinu.

### 1. Vytvoření nebo výběr projektu Google Cloud

Otevřete konzoli Google Cloud.

Vytvořte nový projekt nebo vyberte existující projekt určený pro instalaci Joomla.

Konfigurace OAuth a přihlašovací údaje náleží tomuto projektu.

### 2. Konfigurace platformy Google Auth Platform

Otevřete:

    Google Auth Platform

Nakonfigurujte:

    Značku
    Cílovou skupinu
    Přístup k datům

Minimálně nakonfigurujte:

*   název aplikace
*   e-mail podpory
*   kontaktní údaje vývojáře
*   zamýšlenou cílovou skupinu

V organizaci Google Workspace může aplikace určená pouze uživatelům uvnitř organizace běžně používat interní cílovou skupinu.

U externích aplikací nakonfigurujte odpovídající stav publikování a testovací uživatele.

### 3. Konfigurace oboru Gmail

Pro přístup Gmail SMTP přes OAuth použijte:

    https://mail.google.com/

Tím získáte přístup OAuth potřebný k ověřování Gmail SMTP.

Google tento obor považuje za citlivý nebo omezený, takže u veřejných aplikací mohou platit další požadavky na ověření Google.

U soukromého organizačního použití, zejména se službou Google Workspace, se požadavky mohou lišit.

### 4. Vytvoření klienta OAuth

Otevřete:

    Google Auth Platform
    → Klienti

Vytvořte nového klienta OAuth.

Zvolte:

    Webová aplikace

Joomla je webová aplikace na straně serveru a vyžaduje webového klienta OAuth.

### 5. Nakonfigurujte identifikátor URI pro přesměrování

V klientovi OAuth přidejte autorizovaný identifikátor URI pro přesměrování:

    https://www.example.com/administrator/index.php?option=com_config&task=mail.oauth2callback&format=raw

Použijte přesnou adresu URL Joomla.

Je nutné zaregistrovat úplnou adresu URL zpětného volání.

Registrace pouze:

    https://www.example.com

nestačí.

### 6. Publikujte nebo povolte aplikaci

V závislosti na nakonfigurované cílové skupině a typu účtu Google může být nutné aplikaci publikovat nebo explicitně přidat uživatele jako testovací uživatele.

Před řešením problémů v Joomla ověřte, zda účet používaný pro SMTP skutečně smí autorizovat aplikaci OAuth.

Po změně:

*   cílové skupiny
*   testovacích uživatelů
*   požadovaných oborů
*   stavu publikování
*   konfigurace klienta OAuth

vyčkejte určitou dobu, než se změny projeví.

V některých případech to může trvat přibližně až jednu hodinu.

### 7. Zkopírujte přihlašovací údaje OAuth

Google poskytuje:

    ID klienta
    Tajný klíč klienta

ID klienta Google obvykle vypadá podobně jako:

    123456789012-example.apps.googleusercontent.com

Zkopírujte obě hodnoty do Joomla.

Tajný klíč klienta uchovávejte v tajnosti.

### 8. Nakonfigurujte Joomla

Použijte:

    Hostitel SMTP:
    smtp.gmail.com
    
    Port SMTP:
    587
    
    Zabezpečení SMTP:
    STARTTLS
    
    Ověřování SMTP:
    OAuth 2.0
    
    E-mailová adresa odesílatele:
    user@example.com
    
    Uživatelské jméno SMTP:
    user@example.com

**E-mailová adresa odesílatele** a **Uživatelské jméno SMTP** by se obvykle měly shodovat.

Použití jiné adresy odesílatele může vyžadovat další konfiguraci aliasu nebo delegování v Google Workspace nebo Gmailu.

#### ID klienta Google OAuth2

Použijte ID klienta OAuth vytvořené v Google Cloud.

#### Tajný klíč klienta Google OAuth2

Použijte tajný klíč vytvořený pro klienta Google OAuth.

#### Obor Google OAuth2

https://mail.google.com/

#### Autorizační adresa URL Google OAuth2

https://accounts.google.com/o/oauth2/v2/auth

#### Adresa URL tokenu Google OAuth2

https://oauth2.googleapis.com/token

### 9. Autorizujte účet

Uložte konfiguraci Joomla.

Spusťte autorizaci OAuth.

Joomla přesměruje správce na Google.

Přihlaste se pomocí účtu Gmail nebo Google Workspace nakonfigurovaného jako:

    Uživatelské jméno SMTP

Schvalte požadované oprávnění Gmailu.

Google přesměruje zpět na Joomla.

Joomla vymění autorizační kód za tokeny OAuth a uloží obnovovací token.

Obnovovací token se poté používá k vyžádání nových krátkodobých přístupových tokenů, kdykoli je vyžadováno ověření SMTP.

## Závěrečná kontrola

Po dokončení nastavení ověřte následující:

*   Ověřování SMTP je nastaveno na `OAuth 2.0`.
*   E-mailová adresa odesílatele odpovídá uživatelskému jménu SMTP.
*   Uživatelské jméno SMTP odpovídá autorizované poštovní schránce.
*   ID klienta je správné.
*   Tajný klíč klienta je správný.
*   Obor odpovídá poskytovateli.
*   Autorizační adresa URL je správná.
*   Adresa URL tokenu je správná.
*   Adresa URL zpětného volání Joomla je u poskytovatele zaregistrována přesně.
*   Aplikace OAuth je pro dotčeného uživatele povolena nebo publikována.
*   Změny na straně poskytovatele měly dostatek času na projevení.
*   Joomla úspěšně dokončila autorizaci OAuth.
*   Joomla obdržela obnovovací token.
*   Testovací e-mail z Joomla lze úspěšně odeslat.

*Přeložil openai.com*