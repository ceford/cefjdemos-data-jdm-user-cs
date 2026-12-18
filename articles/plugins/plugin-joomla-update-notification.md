<!--
{
    "source": "https://docs.joomla.org/J3.x:Plugin_Joomla_Update_Notification",
    "title": "Ozn\u00e1men\u00ed o aktualizaci Joomla!",
    "description": " ",
    "author": ""
}
-->

## Ikona a úloha

Existují dva pluginy s podobnými názvy:

* **Rychlá ikona – Oznámení o aktualizaci Joomla!**
* **Úloha – Oznámení o aktualizaci Joomla!**

První kontroluje aktualizace Joomla a upozorní vás, když navštívíte domovskou
stránku nástěnky. Má jeden parametr: skupinu tohoto pluginu (tato hodnota se
porovnává s hodnotou skupiny používanou v modulech rychlých ikon pro vložení
ikon).

Druhý pravidelně kontroluje dostupnost nových verzí Joomla!. Když je nějaká
nalezena, spustí úlohu, která odešle superuživatelům e-mail s připomenutím
aktualizace. E-mail lze přizpůsobit prostřednictvím nabídky *Systém → Šablony
e-mailů*.

E-maily odesílané systémovými pluginy Oznámení o aktualizaci Joomla! mají
pomoci udržovat software v aktuálním stavu, což přispívá k zabezpečení webu.
Aktualizace by měly být nainstalovány co nejdříve po vydání.

## Stav pluginů

Dva samostatné pluginy mohou být každý povolený nebo zakázaný.

- Je-li **Rychlá ikona ... Zakázána**, ikona *Kontrola Joomla ...* na domovské nástěnce zůstává neaktivní, ale můžete ji vybrat a přejít na stránku aktualizace Joomla.
- Je-li **Úloha ... Zakázána:** úloha pro odeslání e-mailu se nespustí.

## Parametry úlohy

V nabídce administrátora přejděte do části **Systém / Naplánované úlohy** a v
seznamu *Naplánované úlohy* vyberte položku **Oznámení o aktualizaci**. Na této
stránce je několik karet s parametry a informacemi, které můžete v případě
potřeby zobrazit a změnit.

### Frekvence e-mailových oznámení

Frekvence spouštění úlohy je ve výchozím nastavení nastavena na 24 hodin. To
znamená, že web Joomla bude v intervalu 24 hodin kontrolovat aktualizace jádra
a všech nainstalovaných rozšíření, pluginů, modulů a šablon. Hodnota 0 by
odeslala e-mail s oznámením o aktualizaci při každém přístupu na web. Hodnota 0
je určena pouze pro testování!

Upozorňujeme, že úloha se spouští na základě aktivity webu. Pokud jste jediným
uživatelem, spustí se při vaší další návštěvě, pokud od poslední návštěvy uplynulo
více než 24 hodin.

### E-maily superuživatelů

E-mailové oznámení se odesílá pouze uživatelům s oprávněním superuživatele. Toto
pole umožňuje vybrat, kteří superuživatelé budou e-mailová oznámení dostávat.

- Pokud pole ponecháte prázdné, e-mail s oznámením o aktualizaci obdrží všichni superuživatelé webu.
- Chcete-li omezit, kteří superuživatelé budou oznámení o aktualizaci dostávat, zadejte sem e-mailové adresy superuživatelů. Pokud je superuživatelů více, oddělte e-mailové adresy čárkou.

### Jazyk e-mailu

Oznámení lze odeslat v libovolném jazyce, který na svém webu používáte.

- **Automaticky (výchozí)** odešle e-mail s oznámením o aktualizaci ve výchozím jazyce webu.
- Výběr jiného jazyka než Automaticky (výchozí) vynutí odesílání e-mailů s oznámením o aktualizaci v tomto konkrétním jazyce.

## Tipy

- Chcete-li vypnout e-mailová oznámení o aktualizacích Joomla!, jednoduše plugin zakažte.
- Text předmětu a těla e-mailu lze upravit v seznamu **Systém / Šablony e-mailů**. Vyberte položku **Joomla: Oznámení o aktualizaci**. Na vícejazyčném webu bude v aktuálně vybraném jazyce.
  - **Předmět** Všimněte si, že zástupné symboly {SITENAME} – {URL} jsou nahrazeny při odesílání zprávy.
  - **Tělo** I zde jsou další zástupné symboly!

*Přeložil openai.com*