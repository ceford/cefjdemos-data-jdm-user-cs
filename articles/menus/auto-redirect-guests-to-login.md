<!--
{
    "source": "https://docs.joomla.org/Auto_redirect_guests_to_login",
    "title": "Automaticky p\u0159esm\u011brovat hosty na p\u0159ihl\u00e1\u0161en\u00ed",
    "description": " ",
    "author": ""
}
-->

## Požadovaná funkce

Předpokládejme, že máte některé položky nabídky, které vyžadují, aby byl uživatel
přihlášen, například *Odeslat článek*. Chcete, aby všichni uživatelé mohli
vidět položku nabídky s omezeným přístupem bez ohledu na to, zda jsou přihlášeni.
Požadované chování je následující.

* Pokud je uživatel přihlášen, přejde přímo na položku nabídky s omezeným přístupem.
* Pokud uživatel není přihlášen, zobrazí se mu přihlašovací formulář a po úspěšném přihlášení pokračuje na stránku s omezeným přístupem.
* Pokud uživatel není registrován, má možnost se zaregistrovat nebo přejít na jinou stránku.

## Řešení

V Joomla! to provedete následujícím způsobem.

1.  V seznamu **Nabídky** vytvořte novou nabídku, například s názvem **Skrytá nabídka**.
2.  Přidejte všechny položky nabídky, které budou přístupné pouze registrovaným uživatelům
    (například *Odeslat článek*). Nastavte požadovanou úroveň přístupu
    těchto položek nabídky na **Registrovaní**.
3.  Pro *Skrytou nabídku* NEVYTVÁŘEJTE modul. Nebude
    zobrazena na žádné stránce, takže modul nepotřebuje.
4.  Vytvořte svou *skutečnou* nabídku, například s názvem **Nabídka webu**, a položku nabídky,
    která se bude zobrazovat všem uživatelům, například *Odeslat článek*.
    - Typ položky nabídky bude **Alias položky nabídky**, který najdete
    v části **Systémové odkazy** v nabídce Typ položky nabídky.
    - Parametr *Položka nabídky* bude nastaven na položku nabídky *Odeslat článek*
      ve *Skryté nabídce**.
    - Úroveň přístupu této položky nabídky bude **Veřejné**, protože ji každý
      musí mít možnost zobrazit a používat.
5.  Vytvořte modul pro *Nabídku webu* stejně jako pro jakoukoli jinou nabídku.
6.  Pokud chcete podnabídky, ujistěte se, že jste položky podnabídek přidali do
    **Nabídky webu**, nikoli do **Skryté nabídky**.

Když nyní host (nepřihlášený uživatel) přejde na položku nabídky *Odeslat článek*,
bude přesměrován na přihlašovací stránku. Pokud je přihlášení úspěšné, uživatel
bude přesměrován na stránku **Odeslat článek** s omezeným přístupem. Pokud je již
přihlášen, přesměrování proběhne okamžitě.

## Příklad

Pro následující položky nabídky:

1.  Domů
2.  Blog
3.  Wiki
4.  Adresář
5.  Inzeráty
6.  FAQS
7.  Obchod
8.  Kontaktujte nás

Všechny položky nabídky by měly být v uživatelské části webu viditelné pro všechny,
ale položky 3, 4, 5, 6 a 7 by měly být přístupné pouze **Registrovaným** uživatelům.

V tomto případě jsou položky nabídky 3 až 7 umístěny ve *skryté* nabídce a jejich
parametr **Přístup** je nastaven na **Registrovaní**. Položky 3 až 7 mají
ve *skutečné* nabídce položky nabídky typu *Alias* a jejich parametry
**Přístup** jsou nastaveny na **Veřejné**.

*Přeložil openai.com*