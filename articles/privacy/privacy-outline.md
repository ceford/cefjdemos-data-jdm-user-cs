<!--
{
    "source": "https://docs.joomla.org/Help4.x:Components_Privacy_Outline",
    "title": "P\u0159ehled ochrany osobn\u00edch \u00fadaj\u016f",
    "description": " ",
    "author": ""
}
-->

## Obsah

Sada nástrojů ochrany osobních údajů Joomla se skládá z následujících částí:

- **Komponenta pro administrátory** Spravuje žádosti uživatelů o ochranu osobních údajů.
- **Modul – Panel ochrany osobních údajů** Umísťuje panel ochrany osobních údajů na hlavní panel.
- **Modul – Žádosti o ochranu osobních údajů** Umísťuje panel žádostí o ochranu osobních údajů na
  panel ochrany osobních údajů.
- **Modul – Stav ochrany osobních údajů** Umísťuje panel stavu ochrany osobních údajů na
  panel ochrany osobních údajů.
- **Položka nabídky – Vytvořit žádost** Zobrazuje formulář pro zobrazení žádosti o informace. Bude vytvořeno.
- **Plugin – Systém – Souhlas s ochranou osobních údajů** Přidává pole souhlasu do formulářů s osobními
  údaji, například do registrace. Bude povoleno.
- **Plugin – Uživatel – Podmínky** Vyžaduje souhlas uživatele s podmínkami webu. Bude povoleno.
- **Plugin – Obsah – Potvrzení souhlasu** Přidává do formuláře povinné zaškrtávací políčko, například do
  základního kontaktního formuláře. Bude povoleno.
- **Plugin – Ochrana osobních údajů – Různé** Další pluginy, ve výchozím nastavení povolené,
  bez významných parametrů k nastavení.

Po instalaci je sada nástrojů ochrany osobních údajů připravena k použití administrátorem
bez povolení pluginů nebo vytvoření položky nabídky.

## Pracovní postup

Toto je typická posloupnost událostí:

- Přijde žádost o informace. Musí obsahovat platnou e-mailovou adresu
  subjektu údajů. Subjekt nemusí být registrovaným uživatelem.
  Subjektem může být například kontakt přidaný administrátorem.
- Pokud zprávu neodeslal subjekt prostřednictvím formuláře osobních
  údajů na webu:
  - Administrátor přejde na
    **Uživatelé → Ochrana osobních údajů → Žádosti → Nová** a vytvoří novou
    žádost o informace. Na uvedenou e-mailovou adresu je odeslána zpráva
    s výzvou, aby subjekt potvrdil, že jde o skutečnou žádost.
- Pokud je zpráva odeslána prostřednictvím formuláře osobních údajů na webu, subjekt
  automaticky obdrží zprávu s žádostí o potvrzení.
- Subjekt vybere odkaz v e-mailové zprávě a otevře potvrzovací formulář. Po odeslání
  subjekt uvidí potvrzovací zprávu.
- Administrátor uvidí, že Soukromé zprávy v záhlaví obsahují nevyřízené zprávy.
  K dispozici bude také systémová e-mailová zpráva.
- Administrátor přejde na **Uživatelé → Ochrana osobních údajů → Žádosti** a
  uvidí, že stav žádosti se změnil na **Potvrzeno**.
- U žádosti o export údajů jsou k dispozici tlačítka Exportovat a E-mail.
  - Administrátor vybere tlačítko Exportovat, aby si prohlédl
    údaje, které budou exportovány. Jsou ve formátu XML, ale ve Firefoxu se zobrazují přehledně.
  - Administrátor vybere tlačítko E-mail a odešle exportované údaje subjektu.
- U žádosti o odstranění údajů je k dispozici tlačítko Odstranit.
  - Administrátor vybere tlačítko Odstranit, aby anonymizoval údaje
    uživatele. Uživatel se již nebude moci přihlásit.
- Výběrem e-mailové adresy subjektu údajů otevřete formulář Kontrola žádosti o informace.
- Vyberte tlačítko Dokončit na panelu nástrojů.
- Seznam žádostí o informace zobrazí stav Dokončeno a tlačítka akcí
  zmizí.

Upozorňujeme, že tato sada nezobrazuje formulář oprávnění souborů cookie.

*Přeložil openai.com*