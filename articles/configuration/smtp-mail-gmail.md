<!--
{
    "source": "https://docs.joomla.org/How_to_debug_SMTP_mail_in_Joomla_4",
    "title": "SMTP po\u0161ta a Gmail",
    "description": " ",
    "author": ""
}
-->

## Úvod

Na stránce Globální konfigurace, v panelu Server, je možnost vybrat agenta
pro doručování pošty. Výchozí nastavení je *PHP Mail*. Pokud toto nefunguje,
může vám být doporučeno použít SMTP. Používá stejný mechanismus jako vaše
poštovní aplikace. Je třeba správně nastavit několik položek. Stručně:

Přejděte do **Globální konfigurace** a vyberte kartu **Server**. Vyhledejte
panel *Pošta* poblíž dolní části formuláře.

- **Mailer** nastavte na SMTP. Zobrazí se několik dalších polí
- **SMTP Host** Ve výchozím nastavení je localhost, ale to pravděpodobně nebude fungovat. Je třeba jej nastavit na hostitele, který zpracovává vaši odchozí poštu, například účet Gmail.
- **SMTP Port** Výchozí hodnota je 25. Ověřte, že tuto hodnotu očekává váš SMTP hostitel.
- **SMTP Security** Výchozí hodnota je *None*, ale pravděpodobně budete potřebovat STARTTLS.
- **SMTP Authentication** Nemusí být vyžadováno, pokud používáte domácí síť, která u odchozích e-mailů nevyžaduje ověření. V opačném případě:
- **SMTP Username** a **SMTP Password** zadejte hodnoty, které používáte pro přístup ke svému e-mailovému účtu přes internet.
- Vyberte tlačítko **Send Test Mail**.

## Použití Gmailu

Pokud máte funkční účet Gmail, můžete Gmail použít jako svůj poštovní
server jeho nastavením v globální konfiguraci.

Na kartě serveru nastavte následující:

- Mailer: SMTP
- SMTP Host: smtp.gmail.com
- SMTP Port 465
- SMTP Security: SSL/TLS
- SMTP Authentication: Yes
- Nastavte další dvě položky pomocí svých údajů. Je třeba použít heslo
  specifické pro aplikaci (ASP), popsané níže.
- SMTP Username: vaše uživatelské jméno Gmailu
- SMTP Password: heslo specifické pro aplikaci (ASP), které jste vygenerovali,
  jak je popsáno níže.

Fungují také následující kombinace:

- SMTP Port 587
- SMTP Security: STARTTLS
- SMTP Port 25
- SMTP Security: STARTTLS

Modul SSL nemusí být v Apache povolen.

Rozšíření OpenSSL musí být povoleno v PHP. Podrobnosti najdete na
[stránce instalace php.net](https://www.php.net/manual/en/openssl.installation.php).

Pokud v systému Windows používáte WAMP, modul openssl není ve výchozím nastavení
povolen a je třeba jej povolit. Postupujte takto:

1.  Otevřete soubor php.ini a odkomentujte řádek `extension=php_openssl.dll`
    odstraněním středníku ; ze začátku řádku.
2.  Uložte soubor php.ini a restartujte službu Apache.

Upozorňujeme, že pokud v Gmailu používáte dvoufázové ověření, musíte přidat nové
heslo v nabídce Nastavení - Účty - Změnit nastavení účtů - Ostatní
nastavení účtu Google - Zabezpečení - Dvoufázové ověření - Spravovat
hesla specifická pro aplikace.

Když je nové heslo specifické pro aplikaci (ASP) zobrazeno ve skupinách
po čtyřech znacích oddělených mezerami, ujistěte se, že **mezery
NEZADÁVÁTE** do hesla SMTP v nastavení poštovního serveru v systému Joomla.

- Hesla specifická pro aplikace (ASP): Viz stránka podpory Google s názvem
  [Přihlášení pomocí hesel aplikací](https://support.google.com/accounts/answer/185833).
- Dvoufázové ověření: Viz stránka podpory Google s názvem
  [Zapnutí dvoufázového ověření](https://support.google.com/accounts/answer/185839).

## Ladění

Pokud se pošta neodešle nebo nikdy nedorazí:

- Vyberte **Pluginy** z **Domovský panel → panel Web**.
- Vyhledejte a povolte plugin **Systém - Ladění** a nakonfigurujte jej:
- Nastavte **Povolené skupiny** na *Super Users*, aby byl výstup ladění omezen pouze na vaši vlastní přihlašovací relaci v administraci i na webu. Pokud se nechcete přihlašovat na web jako Super User, vytvořte pro své testovací činnosti jedinečnou skupinu uživatelů a vyberte tuto skupinu uživatelů ze seznamu povolených skupin uživatelů.
- **Uložit a zavřít**

- Vyberte **Globální konfigurace** z **Domovský panel → panel Web**.
- Na kartě *Systém* nastavte **Ladění systému** na *Ano*.
- Na kartě *Server* nastavte **Hlášení chyb** na *Maximum*.
- Na kartě *Protokolování* si poznamenejte obsah položky *Cesta ke složce protokolů*,
  obvykle *\[něco\]/administrator/logs*.
- Nastavte **Protokolovat téměř vše** na *Ano*.
- V panelu *Vlastní protokolování* nastavte pole *Kategorie protokolů* na *mail*
  (bez uvozovek).
- Kliknutím na **Uložit** uložte nastavení ladění.
- Na kartě **Server** vyberte ve spodní části stránky tlačítko *Odeslat testovací e-mail*.

Pokud během testování dojde k problémům v kódu, měli byste obdržet *trasování zásobníku*,
které vám nebo ostatním pomůže problém diagnostikovat. Vyhledejte také ve složce
protokolů soubor s názvem jako *administrator/logs/everything.php* a otevřete jej
v textovém editoru. Může pomoci zjistit, co bylo zaznamenáno při odesílání zprávy.

*Přeložil openai.com*