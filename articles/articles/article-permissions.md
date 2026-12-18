<!--
{
    "source": "https://docs.joomla.org/J6.x:Access_Control",
    "title": "\u010cl\u00e1nek: Upravit \u2013 Opr\u00e1vn\u011bn\u00ed",
    "description": " ",
    "author": ""
}
-->

## Úvod

Joomla poskytuje sofistikovaný systém *řízení přístupu* založený na
*úrovních přístupu* a *uživatelských skupinách*. Je popsán v článku
[Řízení přístupu](jdocmanal?article=user/users/access-control) v části
*Uživatelé* této příručky.

Zde uvedený popis se týká karty *Oprávnění* formuláře *Článek: Upravit*.
Její nastavení může působit podivně, pokud nejste obeznámeni se systémem
řízení přístupu Joomla.

## Snímek obrazovky

![Karta oprávnění článku s vybraným autorem](../../../cs/images/articles/article-permissions/01-articles-edit-permissions-tab.png)

Může být překvapivé, že se zdá, že autor nemá oprávnění upravovat
článek!

## Uživatelské skupiny ve frontendu a backendu

Pokud neznáte standardní uživatelské skupiny Joomla, je dobré vědět, že
*Autor*, *Editor* a *Vydavatel* jsou uživatelské skupiny frontendu. Nemohou se
přihlásit do backendu. Svoji práci při vytváření, úpravách a publikování článků
provádějí pomocí formulářů pro úpravu článků ve frontendu. *Manažer* a
*Administrátor* jsou uživatelské skupiny s přístupem do frontendu i backendu
a mohou upravovat články pomocí formulářů pro úpravu v backendu i frontendu.

## Přístup autora k úpravám

Proč se ve formuláři Oprávnění u skupiny Autor zobrazuje položka *Upravit*
jako **Není povoleno (zděděno)**?

Existuje jednoduché vysvětlení. Pokud zavřete formulář pro úpravu a přejdete na
stránku *Články: Možnosti* pomocí tlačítka *Možnosti* na panelu nástrojů v
seznamu *Články*, karta *Oprávnění* zde ukazuje, že člen skupiny Autor má
další oprávnění: *Vytvořit* a *Upravit vlastní*. Právě tato oprávnění umožňují
autorovi vytvářet články a upravovat vlastní články.

Oprávnění ve formuláři *Článek: Upravit* tedy členovi skupiny Autor
neumožňují upravovat články vytvořené někým jiným.

*Přeloženo openai.com*