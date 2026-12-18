<!--
{
    "source": "https://docs.joomla.org/Get_locally_hosted_Joomla!_website_e-mail_functions_to_work",
    "title": "E-mail z lok\u00e1ln\u00edho hostitele",
    "description": " ",
    "author": ""
}
-->

## Lokální hosting

Většina poskytovatelů internetových služeb blokuje port 25, takže nemůžete odesílat e-maily z vlastního počítače prostřednictvím vlastního serveru SMTP. Slouží to k blokování spammerů. Pokud nemáte v úmyslu rozesílat spam, můžete použít poštovní server svého poskytovatele internetových služeb.

Chcete-li používat e-mailovou funkci prostřednictvím serveru SMTP svého poskytovatele internetových služeb, i když hostujete vlastní web Joomla na vlastním počítači, přihlaste se ke svému webu Joomla jako superuživatel a přejděte na kartu **Server** na stránce **Globální konfigurace**. V části **Pošta** by vaše údaje měly vypadat následovně:

    E-mailová adresa odesílatele: someone@example.com (obvykle vy)
    Jméno odesílatele: SomeName

    Poštovní program: SMTP
    Hostitel SMTP: smtp.charter.net (údaj, který vám poskytne váš poskytovatel internetových služeb pro jeho servery SMTP)
    Cesta k Sendmailu: /usr/sbin/sendmail
    Port SMTP: 25
    Zabezpečení SMTP: STARTTLS
    Ověření SMTP: Ano (nebo Ne)
    Uživatelské jméno SMTP: johndoe (uživatelské jméno k jednomu z vašich e-mailových účtů u poskytovatele internetových služeb)
    Heslo SMTP: trr33459 (heslo k jednomu z vašich e-mailových účtů u poskytovatele internetových služeb)
Odešlete testovací zprávu a ověřte, zda vše funguje.

Uživatelské jméno SMTP, heslo a hostitel jsou stejná pole, která vyplňujete při přidávání účtu v aplikaci Outlook Express, Eudora nebo v libovolném e-mailovém klientovi, který můžete používat na svém počítači.

Můžete narazit na problémy s rozšířeními, která mění adresu *Odesílatel* v odesílaných e-mailech. Například rozšíření ProjectFork někdy odesílá e-maily, jako by pocházely od osoby, která projekt řídí. To může způsobit problém, protože některé servery SMTP poskytovatelů internetových služeb nepovolí adresu „from“, která neodpovídá uživatelskému jménu (např. Rogers v Kanadě). Zobrazí se zpráva podobná této:
„PHPMAILER_FROM_FAILEDname@whatever.com.“ Řešením je zajistit, abyste pro své uživatele vždy používali platnou e-mailovou adresu od svého poskytovatele internetových služeb.

*Přeložil openai.com*