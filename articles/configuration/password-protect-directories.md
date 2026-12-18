<!--
{
    "source": "https://docs.joomla.org/How_do_you_password_protect_directories_using_htaccess%3F",
    "title": "Ochrana adres\u00e1\u0159\u016f heslem",
    "description": " ",
    "author": ""
}
-->

## Úvod

Možná budete chtít chránit adresář nebo celý web před veřejným přístupem. Jedním
z důvodů může být zamezení veřejného přístupu k vývojovému webu. Přístup získají
pouze ti, kteří znají uživatelské jméno a heslo. Dalším důvodem může být
paranoia – například ochrana složky administrátora, aby uživatelé museli zadat
uživatelské jméno a heslo už při samotném přístupu k přihlašovacímu formuláři
administrátora Joomla.

Zde popsaná metoda je určena pro servery Apache používající soubor *.htaccess*.

### Upozornění ze serveru Apache.org

Základní autentizace by neměla být považována za bezpečnou v žádném
obzvlášť přísném smyslu slova bezpečná. Přestože je heslo
na serveru uloženo v zašifrovaném formátu, může být z klienta
na server přenášeno v nezakódované podobě přes síť. Kdokoli, kdo odposlouchává
pomocí libovolného druhu snifferu paketů, bude moci přečíst uživatelské jméno a
heslo při jejich přenosu.

Uživatelské jméno a heslo se odesílají s každým požadavkem,
nejen při prvním zadání uživatelem. Sniffer paketů proto nemusí
odposlouchávat v nějaký zvlášť vhodný okamžik, ale pouze dostatečně
dlouho, aby zachytil jediný požadavek přenášený po síti.

Kromě toho se po síti v nezabezpečené podobě přenáší také samotný obsah,
takže pokud web obsahuje citlivé informace, měl by k nim stejný sniffer paketů
přístup, i kdyby uživatelské jméno a heslo nebyly použity k získání přímého
přístupu k webu.

Základní autentizaci nepoužívejte pro nic, co vyžaduje skutečné zabezpečení.
Pro většinu uživatelů představuje překážku, protože jen velmi málo lidí vynaloží
úsilí nebo má potřebný software či vybavení k získání
hesel. Pokud by však někdo chtěl získat přístup, vyžadovalo by to
z jeho strany jen velmi málo.

Základní autentizace přes připojení SSL je však bezpečná,
protože vše bude zašifrováno včetně uživatelského jména
a hesla.

## Použití cPanelu

Pokud používáte hostingovou službu, měli byste použít její metodu ochrany
adresářů. Například cPanel má možnost s názvem Ochrana soukromí adresáře. Po
jejím výběru můžete přejít do libovolného adresáře a nastavit pro něj název. Poté
budete mít možnost vytvořit uživatelské jméno a heslo pro pojmenovaný adresář.
Jednoduché, že?

Když se nyní podíváte do chráněného adresáře, najdete nový soubor .htaccess
obsahující něco podobného následujícímu nastavení pro ochranu složky Joomla
api:

```
#----------------------------------------------------------------cp:ppd
# Section managed by cPanel: Password Protected Directories     -cp:ppd
# - Do not edit this section of the htaccess file!              -cp:ppd
#----------------------------------------------------------------cp:ppd
AuthType Basic
AuthName "API"
AuthUserFile "/home/username/.htpasswds/public_html/[jroot]/api/passwd"
Require valid-user
#----------------------------------------------------------------cp:ppd
# End section managed by cPanel: Password Protected Directories -cp:ppd
#----------------------------------------------------------------cp:ppd
```

Je důležité si uvědomit, že ochrana adresáře v cPanelu může používat
stejný soubor .htaccess, který Joomla používá k jiným účelům.

Pokud se podíváte do uvedeného souboru passwd, uvidíte uživatelské jméno, které jste zadali,
a zašifrovanou verzi hesla.

Ochranu lze odstranit zopakováním tohoto postupu a zrušením zaškrtnutí políčka
`Chránit tento adresář heslem.` Tím se ze souboru .htaccess odstraní sekce
autentizace. Soubor .htaccess se tím neodstraní!

## Pravidla .htaccess

Všechny potřebné kroky můžete provést ručně. Tento nástroj vám může pomoci:

<a href="https://www.htaccessredirect.net/"
 rel="nofollow noreferrer noopener"><em>generátor</em>
.htaccess</a>

Vytvoří pro vás potřebné soubory. Je nutné zadat uživatelské jméno,
heslo a cestu.

Vyplňte dvě části: **Soubor chráněný heslem** a **Generátor htpasswd**
a poté vyberte tlačítko `Generovat kód`. Získáte text pro soubor
.htaccess a text pro soubor .htpasswd v samostatných polích.
Příklady:
```
//Password Protect file
<Files /admin>
AuthName "Prompt"
AuthType Basic
AuthUserFile /home/user/.htpasswd
Require valid-user
</Files>
```

```
John:$apr1$a3dbt6j7$KJQr137CY9QuN6tYl6M4Z1
```

*Přeložil openai.com*

