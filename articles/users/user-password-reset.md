<!--
{
    "source": "https://docs.joomla.org/J4.x:User_Password_Reset",
    "title": "Obnoven\u00ed hesla u\u017eivatele",
    "description": " ",
    "author": ""
}
-->

## Obnovení uživatelem

Pokud mají uživatelé povoleno přihlášení k webu a uživatel si nemůže vzpomenout ani na uživatelské jméno, ani na heslo, je nejlepší vyžadovat, aby si své přihlašovací údaje obnovil sám pomocí odkazů v přihlašovacím formuláři:

![modul přihlášení uživatele webu](../../../cs/images/users/user-password-reset/01-user-site-login-module.png)

V každém případě vede výběr odkazu na formulář pro zadání e-mailové adresy přiřazené k účtu:

![formulář pro obnovení zapomenutého hesla na webu](../../../cs/images/users/user-password-reset/02-user-forgot-password-reset.png)

Celý proces provede uživatel bez nutnosti zásahu administrátora. Toto je ověřovací formulář pro zapomenuté heslo:

![potvrzovací formulář pro zapomenuté heslo na webu](../../../cs/images/users/user-password-reset/03-user-forgot-password-confirm.png)

Nakonec musí uživatel zadat nové heslo:

![formulář pro obnovení zapomenutého hesla na webu](../../../cs/images/users/user-password-reset/04-user-forgot-password-complete.png)

## Obnovení administrátorem

Pokud existuje pouze přihlášení administrátora, musí obnovení hesla uživatele provést superuživatel nebo administrátor. Pokud přihlašovací údaje nezná jediný superuživatel, přečtěte si samostatný článek o obnovení hesla administrátora. V opačném případě:

- V nabídce administrátora vyberte **Uživatelé → Spravovat** nebo na domovském panelu webu vyberte *Uživatelé*.
- Vyhledejte uživatele, který potřebuje obnovit heslo.
- Výběrem propojeného **Jména** otevřete formulář *Uživatel: Upravit*.
- Zadejte nové heslo do polí Heslo a Zopakovat heslo.
- Nastavte pole **Vyžadovat obnovení hesla** na *Ano*.
- **Uložit a zavřít**

![formulář úprav uživatele administrátora](../../../cs/images/users/user-password-reset/05-users-edit-user-john-doe.png)

Poté budete muset uživateli poslat e-mail s novým dočasným heslem v prostém textu. Po přihlášení bude uživatel moci zobrazit domovskou stránku webu, ale každý pokus přejít na jinou stránku jej přesměruje na formulář pro zadání nového hesla.

*Přeloženo webem openai.com*