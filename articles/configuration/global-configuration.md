<!--
{
    "source": "https://docs.joomla.org/J4.x:Global_Configuration",
    "title": "Glob\u00e1ln\u00ed konfigurace",
    "description": " ",
    "author": ""
}
-->

## Přehled

Při instalaci vytvoří web Joomla v kořenovém adresáři webu soubor **configuration.php**. Tento soubor obsahuje hodnoty konfiguračních proměnných, které se vztahují k celému webu. Patří mezi ně například název webu a přihlašovací údaje k databázi zadané během instalačního procesu. Existuje také mnoho dalších proměnných, kterým jsou přiřazeny vhodné počáteční hodnoty.

Formulář Globální konfigurace umožňuje uživateli s oprávněním Super User měnit konfigurační proměnné podle potřeb webu. Kromě proměnných uložených v souboru configuration.php formulář sleduje také informace o protokolování, filtrování a řízení přístupu, z nichž některé jsou uloženy v databázi.

## Snímek obrazovky

Formulář Globální konfigurace obsahuje šest karet, z nichž některé mají dlouhé seznamy parametrů. Pomocí tlačítka *Přepnout vloženou nápovědu* na panelu nástrojů zobrazíte více či méně informací o jednotlivých parametrech.

![Karta webu globální konfigurace](../../../cs/images/configuration/global-configuration/01-site-tab.png)

Některé parametry po výběru zobrazí nebo skryjí jiné parametry. Například tlačítko **Web offline** zobrazí při nastavení *Ano* více polí než při nastavení *Ne*. Při rozbalené vložené nápovědě je většina polí dostatečně dobře zdokumentována a není zde nutné další vysvětlení, kromě několika doplňujících poznámek pro uživatele ke každé kartě.

## Karta Web

### Panel Web

- **Název webu** Toto je název webu, který se zobrazuje v přihlašovacím formuláři administrace a v odkazu Web v titulním pruhu. Změňte jej podle potřeby.
- **Web offline** K této položce je k dispozici samostatný [výukový materiál](jdocmanual?article=user/configuration/site-offline).
- **Výchozí limit seznamu** nastavuje výchozí maximální počet položek na stránku v zobrazeních seznamu. Ve výchozím nastavení je tento parametr nastaven na 20, ale zobrazení seznamu obvykle obsahují rozevírací seznam pro výběr jiných hodnot v rozmezí od 5 do 100. Menší počet hodnot se zpracuje rychleji a vyžaduje méně posouvání uživatelem.

### Panel Metadata

- **Popis metadat webu** Toto je výchozí popis metadat použitý v případě, že takový popis není uveden v poli Popis metadat článku nebo v poli Popis metadat nabídky. Pokud jsou všechna tři pole prázdná, popis metadat se ve výstupu stránky neuvede. Vyhledávače jej často používají k poskytnutí popisného textu stránky. Pokud chybí, mohou vyhledávače použít text z obsahu stránky, který nemusí být vhodný. Doporučuje se popis účelu webu o délce přibližně 20 slov.
- **Práva k obsahu** nastavují položku metadat *rights*. Pokud je to vhodné, popište zde, jaká práva mají ostatní k používání tohoto obsahu. Pokud je tato položka prázdná, metadata se z webových stránek vynechají. Příklad: Creative Commons Attribution 4.0 International License (viz [Creative Commons Licence Chooser](https://creativecommons.org/choose/)).

### Panel SEO

SEO je zkratka pro *optimalizaci pro vyhledávače*. Nastavení v této skupině mění formát adres URL stránek webu, což může mít významný vliv na umístění jednotlivých stránek i celého webu ve vyhledávání. SEO adresy URL jsou lépe čitelné pro člověka.

**Tip** Po provedení jakýchkoli změn v nastavení této skupiny obnovte všechny stránky webu, které jsou již otevřené ve webovém prohlížeči (obvykle k tomu postačí Ctrl+R nebo Cmd+R). Pokud stránku neobnovíte, formát interních webových odkazů již nemusí odpovídat tomu, co Joomla očekává, a odkazy se mohou jevit jako nefunkční.

**Tip** Pokud je to možné, neměňte nastavení SEO po zavedení webu. Může to vést k nefunkčním odkazům z jiných webů a případně k dočasnému poklesu pozic ve vyhledávačích.

- **Unicode aliasy** Změna tohoto parametru zpětně nezmění aliasy, pouze změní chování automatického generování aliasů při budoucích úpravách a vytváření obsahu. Ve výchozím nastavení je použita *Transliterace* (Ne).

### Panel Cookie

- **Doména cookie** Přepíše výchozí doménu cookie webu doménou zde zadanou. Nejčastější situací, kdy je to potřeba, je propojení webu Joomla s jinými weby (například fórem nebo elektronickým obchodem) v subdoménách webu Joomla. Výchozí doména cookie může být například `www.example.com`, ale použití `.example.com` (povšimněte si úvodní tečky) zde zajistí cookies platné pro jakoukoli subdoménu domény example.com.
- **Cesta cookie** Přepíše výchozí cestu webu, pro kterou je cookie platná, cestou zde zadanou. To může být potřeba, pokud máte několik instalací Joomla v sousedních složkách.

## Karta Systém

![Karta systému globální konfigurace](../../../cs/images/configuration/global-configuration/02-system-tab.png)

### Panel ladění

Položky v tomto panelu jsou dobře vysvětleny v nápovědě v řádku. Pokud
se však setkáte s problémem, který znemožňuje běžný přístup k
rozhraní administrátora, možná budete muset nastavit systém ladění
úpravou souboru configuration.php v textovém editoru. Ve většině
hostingových systémů založených na Linuxu jsou oprávnění souboru
nastavena na hodnotu 444, která brání ukládání z textového editoru.
Před úpravou změňte oprávnění na 644. Poté nastavte
\$debug = `true`; a \$error_reporting = `'maximum'`; a soubor uložte. Nyní
byste měli získat trasování zásobníku, které přesně určí, kde k problému
dochází. Tyto informace můžete použít při hledání pomoci na fórech.
Většina problémů vzniká kvůli nekompatibilním rozšířením třetích stran
nebo problémům v hostingovém prostředí.

## Karta Server

![Karta serveru globální konfigurace](../../../cs/images/configuration/global-configuration/03-server-tab.png)

### Panel pošty

Web Joomla by měl být schopen odesílat odchozí e-maily. Mimo jiné bude
odesílat automatické zprávy vlastníkovi webu, když budou k dispozici
aktualizace. Některé hostingové služby však omezují způsoby, kterými lze
odesílat odchozí poštu.

#### Odeslat testovací e-mail

Před verzí Joomla 5.3 odesílalo tlačítko **Odeslat testovací e-mail**
zprávu na adresu nastavenou v poli **E-mail odesílatele**. Od verze 5.3
se testovací e-mail odesílá přímo na e-mailovou adresu přihlášeného
administrátora.

- Nejprve vyzkoušejte PHP Mail a vyberte tlačítko *Odeslat testovací e-mail*. Pokud e-mail dorazí, je vše připraveno. V opačném případě:
- Vyzkoušejte možnost Sendmail. Pokud nefunguje:
- Vyzkoušejte možnost SMTP. Tu je třeba nastavit pro konkrétní poštovní server. Může jít o server poskytovaný vaší hostingovou službou. Může jít také o účet GMail.
- **Hostitel SMTP** Název hostitele serveru SMTP (např. *smtp.example.com*).
  - **Port SMTP** Port, který se použije při připojování k serveru SMTP. Obvykle to bude *25*, pokud je zabezpečení SMTP nastaveno na *Žádné*, nebo *465* či *587*, pokud je zabezpečení SMTP nastaveno na `SSL/TLS` nebo `STARTTLS`. O použití správného portu se informujte u poskytovatele služby SMTP.
  - **Zabezpečení SMTP** Typ zabezpečení vyžadovaný serverem SMTP: *Žádné*, *SSL/TLS* nebo *STARTTLS*. Výchozí hodnota je *Žádné*.
  - **Ověřování SMTP** Určuje, zda externí server SMTP vyžaduje před přijetím odchozích e-mailů ověření. Výchozí hodnota je *Ne*.
  - **Uživatelské jméno SMTP** Uživatelské jméno, které se použije při připojování k serveru SMTP v režimu SSL nebo TLS. Pokud není vyžadováno ověřování SMTP, lze ponechat prázdné.
  - **Heslo SMTP** Heslo, které se použije při připojování k serveru SMTP v režimu SSL nebo TLS. Pokud není vyžadováno ověřování SMTP, lze ponechat prázdné.

### Použití Gmailu jako poštovního serveru

Pokud máte funkční účet Gmail, můžete Gmail použít jako poštovní
server jeho nastavením v globální konfiguraci. Na kartě serveru nastavte
následující:

- Odesílatel: SMTP
- Hostitel SMTP: smtp.gmail.com
- Port SMTP 465
- Zabezpečení SMTP: SSL/TLS
- Ověřování SMTP: Ano
- Nastavte následující dvě položky podle svých údajů. Musíte použít heslo
  pro konkrétní aplikaci (ASP), které je popsáno níže.
- Uživatelské jméno SMTP: vaše uživatelské jméno Gmailu
- Heslo SMTP: heslo pro konkrétní aplikaci (ASP), které jste vygenerovali
  podle popisu níže.

Fungují také následující kombinace:

- Port SMTP 587
- Zabezpečení SMTP: STARTTLS
- Port SMTP 25
- Zabezpečení SMTP: STARTTLS

#### Poznámky

- Modul SSL nemusí být v Apache povolen.
- Rozšíření OpenSSL musí být povoleno v PHP. Podrobnosti naleznete na [instalační stránce php.net](https://www.php.net/manual/en/openssl.installation.php).
- Pokud v systému Windows používáte WAMP, modul openssl není ve výchozím nastavení povolen a je třeba jej povolit. Postupujte takto:
  - Otevřete soubor php.ini a zrušte komentář u řádku `extension=php_openssl.dll` odstraněním středníku ; ze začátku řádku.
  - Uložte soubor php.ini a restartujte službu Apache.
- Pokud v Gmailu používáte dvoufázové ověření, musíte přidat nové
  heslo v nabídce Nastavení – Účty – Změnit nastavení účtů – Další
  nastavení účtu Google – Zabezpečení – Dvoufázové ověření – Spravovat
  hesla pro konkrétní aplikace.
- Když se nové heslo pro konkrétní aplikaci (ASP) zobrazí ve skupinách po
  čtyřech znacích oddělených mezerami, ujistěte se, že do hesla SMTP v
  nastavení poštovního serveru v Joomla **NEZADÁVÁTE mezery**.
- Hesla pro konkrétní aplikace (ASP): Na stránce podpory Google naleznete informace o tom, jak se [přihlásit pomocí hesel aplikací](https://support.google.com/accounts/answer/185833).
- Dvoufázové ověření: Na stránce podpory Google naleznete informace o tom, jak [zapnout dvoufázové ověření](https://support.google.com/accounts/answer/185839).

## Karta protokolování

![Karta webu globální konfigurace](../../../cs/images/configuration/global-configuration/04-logging-tab.png)

Za běžného provozu by mělo být protokolování webu Joomla vypnuté. Pokud
se vyskytnou problémy, můžete protokolování povolit nastavením pole
**Protokolovat téměř vše** na hodnotu `Ano`. Možnost **Protokolovat
zastaralé API** je určena opravdu pouze vývojářům. Pole **Cesta ke složce
protokolů** zobrazuje umístění protokolů, pokud jste nastavili
protokolování, abyste pomohli s laděním. Protokoly chyb, které tam najdete,
obsahují pouze chyby zachycené systémem Joomla. Mohou existovat i další
chyby, které se objeví pouze v protokolech chyb vašeho serveru.

## Karta textových filtrů

![Karta webu globální konfigurace](../../../cs/images/configuration/global-configuration/05-filters-tab.png)

Nastavení textových filtrů se použije na všechna pole textového editoru
odeslaná uživateli ve vybraných skupinách. Tyto možnosti filtrování poskytují
větší kontrolu nad kódem HTML, který odesílají poskytovatelé obsahu. Můžete
být tak přísní nebo benevolentní, jak potřebujete podle požadavků svého webu.
Filtrování je volitelné a výchozí nastavení poskytuje dobrou ochranu před
značkami běžně spojovanými s útoky na webové stránky.

## Karta oprávnění

![Karta webu globální konfigurace](../../../cs/images/configuration/global-configuration/06-permissions-tab.png)

Oprávnění určují, co mohou uživatelé v jednotlivých uživatelských skupinách
zobrazit a provádět. Položky na kartě Oprávnění nastavují výchozí oprávnění
pro web.

Pod touto kartou najdete podrobné popisy používání nastavení a obecných
principů fungování a nastavení oprávnění v [tutoriálu seznamu řízení přístupu](jdocmanual?article=user/users/access-control).

*Přeložil openai.com*