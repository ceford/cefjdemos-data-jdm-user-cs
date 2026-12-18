<!--
{
    "source": "https://docs.joomla.org/J4.x:Article_Preview",
    "title": "\u010cl\u00e1nek: N\u00e1hled",
    "description": " ",
    "author": ""
}
-->

## Úvod

Před publikováním může být užitečné zobrazit náhled článku. Za tímto účelem
je na panelu nástrojů formuláře *Článek: Upravit* v administraci tlačítko
*Náhled*. Tato funkce však používá uložený článek, nikoli obsah formuláře
editoru. Funkce náhledu není ve formuláři pro úpravu článku v uživatelské části
webu k dispozici.

Možná nebudete chtít článek zviditelnit, dokud nebude dokončen. K tomuto účelu
jsou pro editory v uživatelské části webu a v administraci potřeba různé
strategie.

## Náhled v uživatelské části webu

Jediným způsobem, jak udržet článek v uživatelské části webu částečně soukromý,
je nastavit jeho přístup na *Registrovaní*, aby jej mohli zobrazit pouze
přihlášení uživatelé.

- Přihlaste se do uživatelské části webu.
- U článku, který chcete aktualizovat, vyberte odkaz *Upravit*. Nebo...
- Vyberte tlačítko *Nový článek* pod rozvrženími blogu.
  - Dokud nebude článek připraven k publikování, nastavte úroveň přístupu
    článku na *Registrovaní*.
  - Můžete přidat upozornění *Alert* s informací, že se na článku pracuje:
    `<div class="alert alert-warning">Under Construction</div>`.
- Výběrem možnosti *Uložit a zavřít* zobrazíte článek.

## Náhled v administraci

Po přihlášení do rozhraní administrátora:

- Vyberte článek, který chcete upravit, nebo vytvořte a uložte nový.
- Chcete-li nový článek prozatím ponechat soukromý, nastavte stav na
  *Nepublikováno* nebo jej ponechte ve stavu *Publikováno* a upravte datum
  *Začít publikovat*.
- Proveďte změny a článek *Uložte*.
- Na panelu nástrojů vyberte tlačítko *Náhled*. Mělo by se zobrazit
  vyskakovací okno s náhledem.
- Pokud se zobrazí zpráva *Požadovanou stránku nelze najít*, přihlaste se do
  uživatelské části webu a zkuste to znovu.
- Chcete-li okno s náhledem zavřít, vyberte tlačítko *X* v pravém horním rohu.

![Okno náhledu](../../../cs/images/articles/article-preview/01-article-edit-preview.png)

*Přeložil openai.com*