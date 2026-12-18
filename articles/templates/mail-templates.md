<!--
{
    "source": "https://docs.joomla.org/J5.x:Managing_Mail_Template_Layout",
    "title": "Po\u0161tovn\u00ed \u0161ablony",
    "description": " ",
    "author": ""
}
-->

## Úvod

Poštovní šablony se používají k odesílání systémových e-mailových zpráv v **prostém textu** nebo **HTML**, případně v obou formátech, které se vybírají ve formuláři *Poštovní šablony: Možnosti*. Pokud je vybrána pouze jedna metoda, alternativní možnost nebude ve formuláři pro úpravu zprávy k dispozici. 

Následující snímek obrazovky zobrazuje výběr z 26 standardních dostupných poštovních šablon. Seznam je dostupný výběrem možnosti **Systém -> Poštovní šablony** z nabídky administrátora,

![seznam poštovních šablon](../../../cs/images/templates/mail-templates/01-mail-templates-list.png)

Poštovní zprávy lze přizpůsobit změnou rozvržení, vzhledu a textu tak, aby vyhovovaly potřebám vašeho webu. Můžete například chtít v e-mailech odesílaných zákazníkům použít logo webu a jeho barevné schéma. Přizpůsobení e-mailů odesílaných administrátorům je méně důležité. 

Existují dva způsoby přizpůsobení: prostřednictvím *Poštovní šablony: Možnosti* pro všechny poštovní šablony a prostřednictvím *Nastavení pošty pro jednotlivé šablony*.

## Poštovní šablona: Možnosti

Výběrem tlačítka **Možnosti** na panelu nástrojů seznamu *Poštovní šablony* získáte přístup k celkovému nastavení poštovních šablon. Výběrem tlačítka *Přepnout kontextovou nápovědu* zobrazíte, zda některá pole formuláře obsahují další nápovědu.

![možnosti poštovních šablon](../../../cs/images/templates/mail-templates/02-mail-templates-options.png)

### Formát pošty

Mějte na paměti, že příjemce může nastavit poštovního klienta tak, aby používal jednoduché HTML nebo prostý text a zabránil tak stahování obrázků. Proto může být nejlepší nastavit *Formát pošty* na *Prostý text* nebo *Obojí*.

### Nastavení pošty pro jednotlivé šablony

Pokud je tato možnost nastavena na **Ano**, obsahují formuláře pro úpravu jednotlivých poštovních šablon další kartu *Možnosti*, která umožňuje změnit nastavení pošty pro danou šablonu a volitelně povolit odeslání kopie (BCC) na konkrétní e-mailovou adresu, pokud je zde pole **Odeslat kopii** rovněž nastaveno na **Povoleno**.

## Formulář pro úpravu šablony

V seznamu poštovních šablon můžete vybrat libovolnou šablonu k úpravě. Odkaz s názvem vede na formulář pro úpravu výchozí anglické šablony. Každý příznak je odkazem na stejnou šablonu v daném jazyce.

### Karta Pošta

![formulář pro úpravu poštovní šablony](../../../cs/images/templates/mail-templates/03-mail-template-edit.png)

Obsah oblastí Předmět a Tělo je zpočátku uložen v jazykových řetězcích. Díky tomu lze snadno *Obnovit výchozí předmět* nebo *Tělo*. Jakmile však byla konkrétní poštovní šablona upravena, její pole Předmět a Tělo se ukládají do tabulky `#__mail_templates`. 

Položky ve složených závorkách jsou zástupné značky, které se při odesílání e-mailu nahrazují skutečnými hodnotami. Ve výše uvedeném příkladu by `{SITENAME}` byl název, který jste zvolili pro svůj web. `{Method}` by byla vybraná metoda přenosu pošty: `PHP Mail`, `Sendmail` nebo `SMTP`.

Dostupné zástupné značky se u jednotlivých e-mailů liší. Můžete přidat vlastní zástupné značky, ale to vyžaduje vlastní zásuvný modul, který je popsán v [článku magazínu](https://magazine.joomla.org/all-issues/february-2025/joomla-5-email-templates-how-to-add-variables-via-plugin) z února 2025.

### Karta Možnosti

Tato karta je k dispozici pouze v případě, že je položka *Nastavení pošty pro jednotlivé šablony* ve *Poštovní šablony: Možnosti* nastavena na *Ano*. Níže uvedený obrázek zobrazuje snímek obrazovky s položkou *Nastavení pošty* nastavenou na *Ne*. Pokud je nastavena na *Ano*, zobrazí se další pole formuláře, která přepíší možnosti pošty nastavené v Globální konfiguraci na kartě Server.

![formulář pro úpravu poštovní šablony](../../../en/images/templates/mail-templates/04-mail-template-edit-options.png)

Chcete-li odeslat skrytou kopii odchozího e-mailu na konkrétní e-mailovou adresu, můžete ji zadat do pole *Odeslat kopii na e-mail*.

## Přepsání poštovní šablony

Chcete-li vytvořit přepsání poštovní šablony ve vlastní šabloně:

1. Přejděte na Systém -> Šablony webu -> Otevřete svou šablonu (např. Cassiopeia).
2. Na kartě Vytvořit přepsání vyberte joomla -> mail.
3. Joomla zkopíruje soubor `mailtemplate.php` do adresáře vaší šablony `/html/layouts/joomla/mail/`, kde jej můžete podle potřeby upravit.

Po vytvoření přepsání můžete upravovat rozvržení a styly svých e-mailů, aniž by to ovlivnilo základní šablonu.

## Seznam e-mailových šablon

| Název | Rozšíření | Popis |
|-------|-----------|-------------|
| Protokol akcí uživatelů: Oznamovací e-mail | Protokol akcí uživatelů | E-mail odeslaný administrátorům o nových záznamech v protokolu akcí uživatelů. |
| Globální konfigurace: Testovací e-mail | Konfigurace | Odeslán po kliknutí na tlačítko „Odeslat testovací e-mail“ v globální konfiguraci. Je odeslán na e-mailovou adresu odesílatele nastavenou v nastavení pošty. |
| Kontakty: E-mail kontaktního formuláře | Kontakty | E-mail „Kontaktní formulář“. |
| Kontakty: Kopie e-mailu kontaktního formuláře | Kontakty | Odeslána odesílateli e-mailu s kontaktním formulářem, pokud je povolena a vybrána volitelná možnost „Odeslat kopii odesílateli“. |
| Zprávy: Nová zpráva | Zprávy | E-mail obsahující zprávu vytvořenou v komponentě pro zasílání zpráv. |
| Soukromí: Žádost o export údajů (administrátor) | Soukromí | E-mail informující uživatele, že administrátor vytvořil žádost o export údajů z tohoto webu. |
| Soukromí: Žádost o odstranění údajů (administrátor) | Soukromí | E-mail informující uživatele, že administrátor vytvořil žádost o odstranění údajů z tohoto webu. |
| Soukromí: Žádost o export údajů | Soukromí | E-mail k ověření, že údaje uživatele mají být z webu exportovány. |
| Soukromí: Žádost o odstranění údajů | Soukromí | E-mail k ověření, že údaje uživatele mají být z webu odstraněny. |
| Soukromí: Export údajů uživatele | Soukromí | E-mail s exportem údajů uživatele. |
| Uživatelé: Hromadný e-mail uživatelům | Uživatelé | E-mail „Hromadný e-mail uživatelům“. |
| Uživatelé: Obnovení hesla | Uživatelé | Odeslán uživateli prostřednictvím odkazu „Zapomněli jste heslo?“, například v přihlašovacím formuláři. |
| Uživatelé: Oznámení administrátorovi o novém účtu | Uživatelé | Oznámení administrátorovi, že byl vytvořen nový aktivovaný účet. |
| Uživatelé: Žádost administrátorovi o ověření nového účtu | Uživatelé | Oznámení administrátorům s žádostí o ověření nového ověřeného účtu. |
| Uživatelé: Účet aktivovaný administrátorem | Uživatelé | Oznámení odeslané uživateli, že nový účet byl aktivován administrátorem. |
| Uživatelé: Nový účet s aktivací administrátorem | Uživatelé | Oznámení uživateli o novém účtu, který nyní bude muset aktivovat administrátor. |
| Uživatelé: Nový účet s aktivací administrátorem (s heslem) | Uživatelé | Oznámení uživateli o novém účtu, který nyní bude muset aktivovat administrátor. E-mail obsahuje heslo v čitelné podobě. |
| Uživatelé: Nový účet bez aktivace | Uživatelé | Oznámení uživateli o novém účtu. Účet je již aktivován. |
| Uživatelé: Nový účet bez aktivace (s heslem) | Uživatelé | Oznámení uživateli o novém účtu. Účet je již aktivován. E-mail obsahuje heslo v čitelné podobě. |
| Uživatelé: Nový účet se samoaktivací | Uživatelé | Oznámení uživateli o novém účtu, který nyní bude muset sám aktivovat. |
| Uživatelé: Nový účet se samoaktivací (s heslem) | Uživatelé | Oznámení uživateli o novém účtu, který nyní bude muset sám aktivovat. E-mail obsahuje heslo v čitelné podobě. |
| Uživatelé: Připomenutí uživatelského jména | Uživatelé | Odeslán uživateli prostřednictvím odkazu „Zapomněli jste uživatelské jméno?“, například v přihlašovacím formuláři. |
| Kód odeslaný e-mailem | Vícefaktorové ověřování – Ověřovací kód e-mailem | Odeslán uživatelům ze stránky Vícefaktorové ověřování při použití možnosti „Ověřovací kód e-mailem“. |
| Úloha – Souhlas s ochranou soukromí: Obnovení souhlasu | Úloha – Souhlasy s ochranou soukromí | Připomenutí obnovení souhlasu s ochranou soukromí pro tento web. |
| Joomla: Oznámení o aktualizaci | Úloha – Oznámení o aktualizaci Joomla! | Odesláno administrátorům webu, když zásuvný modul úlohy „Oznámení o aktualizaci Joomla!“ zjistí aktualizaci. |
| Uživatelé: Nový uživatel | Uživatel – Joomla! | Odesláno novému uživateli po jeho vytvoření v administraci. |

*Přeloženo openai.com*