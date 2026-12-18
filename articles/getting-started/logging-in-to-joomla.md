<!--
{
    "source": "https://docs.joomla.org/J4.x:Logging_in_to_Joomla",
    "title": "P\u0159ihl\u00e1\u0161en\u00ed do Joomly",
    "description": " ",
    "author": ""
}
-->

## Úvod

Jednou z velkých předností Joomly! je její flexibilita
při provádění úloh prostřednictvím administrátorského panelu (často
označovaného jako backend) a v případě povolení také při provádění úloh
přímo z frontendové (veřejně přístupné) části webu.

Přístup z frontendu je snadný a efektivní způsob, jak umožnit autorům obsahu
rychle přidávat nebo upravovat články bez nutnosti přecházet do
administrátorského panelu.

Přihlašování do Joomly je nakonfigurováno tak, aby pomocí komponenty Uživatelé
a výkonných úrovní řízení přístupu (ACL) určovalo, co uživatelé mohou vidět a
dělat (nebo nemohou). To znamená, že web Joomla může mít uživatele, kteří
používají pouze backend, některé, kteří používají pouze frontend, a další,
kteří používají obojí.

Následující text popisuje přihlašování a odhlašování z backendu i
frontendu webu Joomla.

**Poznámka:** Administrátor Joomly mohl zakázat přístup z frontendu,
takže všechny úlohy je nutné provádět pomocí administrátorského panelu
backendu.

### Přihlášení administrátora

Přejděte na stránku přihlášení administrátora. Jedná se o webovou adresu
webu doplněnou o `/administrator`, například
my-joomla-website.com/administrator, která otevře stránku přihlášení
administrátora Joomly:

![Přihlašovací formulář administrátora](../../../cs/images/getting-started/logging-in-to-joomla/01-logging-in-to-joomla-administrator-login-form.png)

1.  Zadejte své **Uživatelské jméno**
2.  Zadejte své **Heslo**

Kliknutím na tlačítko **Přihlásit se** přejdete na domovský panel Joomly!

**Poznámka:**

1.  Joomla nabízí možnost nastavit a používat webovou autentizaci. 
    Ta není předmětem tohoto tutoriálu.
2.  Pokud je na webu nainstalováno několik jazyků, budete moci
    před přihlášením vybrat jazyk, který chcete používat, z rozevíracího seznamu.

### Odhlášení administrátora

Chcete-li se odhlásit, vyberte **Uživatelskou nabídku** a poté **Odhlásit se**.

![Odkaz pro odhlášení administrátora](../../../cs/images/getting-started/logging-in-to-joomla/02-logging-in-to-joomla-logout-link.png)

### Přihlášení na webu

Pokud je povolen přístup z frontendu, bude na web přidán přihlašovací formulář.
Joomla nabízí několik způsobů, jak toho dosáhnout. Standardní
instalace obsahuje přihlašovací formulář v postranním panelu webu, ale
může se stát, že na web byla přidána položka v nabídce nebo že se formulář
nachází v zápatí. V některých případech může existovat odkaz *Vytvořit stránku*.
Umístění přihlašovacího formuláře závisí na vzhledu webu.

Tento příklad používá přihlašovací formulář umístěný v pravém postranním panelu.

![Modul přihlašovacího formuláře webu](../../../cs/images/getting-started/logging-in-to-joomla/03-logging-in-to-joomla-site-login-form.png)

V **Přihlašovacím formuláři**

1.  Zadejte své **Uživatelské jméno**
2.  Zadejte své **Heslo**

Klikněte na tlačítko **Přihlásit se**.

Při přihlašování z frontendu webu můžete zůstat na stejné stránce, ze
které jste se přihlašovali, nebo můžete být přesměrováni na stránku svého
profilu. Všimněte si, že přihlašovací formulář bude obsahovat také tlačítko
**Odhlásit se**.

### Odhlášení z webu

![Modul odhlašovacího formuláře webu](../../../cs/images/getting-started/logging-in-to-joomla/04-logging-in-to-joomla-site-logout-form.png)

Chcete-li se odhlásit, přejděte k přihlašovacímu formuláři a klikněte na tlačítko **Odhlásit se**.

## Tipy

- Někteří administrátoři webů Joomla instalují rozšíření, která skrývají nebo
  omezují přístup k administrátorskému panelu backendu. Možná budete
  muset provést další kroky nebo navštívit alternativní přihlašovací URL.
- Pokud provádíte úpravy pomocí přihlášení z frontendu, ušetřete čas tím, že se
  přihlásíte na stránce, kterou chcete upravit.

*Přeložil openai.com*