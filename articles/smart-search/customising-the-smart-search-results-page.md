<!--
{
    "source": "https://docs.joomla.org/Customising_the_Smart_Search_results_page",
    "title": "P\u0159eps\u00e1n\u00ed rozvr\u017een\u00ed chytr\u00e9ho vyhled\u00e1v\u00e1n\u00ed",
    "description": " ",
    "author": ""
}
-->

## Stránky s výsledky

Komponenta Chytré vyhledávání obsahuje pět souborů rozvržení, které můžete
přepsat a vytvořit tak rozvržení podle svých představ. Proces zahájíte
v nabídce administrátora:

* Vyberte **Systém / Šablony webu / Cassiopeia – podrobnosti a soubory**.
* Vyberte kartu **Vytvořit přepsání**.
* V panelu Komponenty vyberte **com_finder**.
* Vyberte položku **Vyhledávání**.
* V panelu Editor vyberte **html / com_finder / search**, abyste zobrazili seznam
  vytvořených souborů přepsání.

Tyto soubory nebudou ovlivněny aktualizacemi Joomly, ale může se vám zobrazit
připomenutí, abyste je zkontrolovali, pokud budou aktualizovány původní zdroje.

## Zobrazení vyhledávání (výchozí rozvržení)

Výchozí rozvržení zobrazení vyhledávání je rozděleno do několika částí:

- výchozí rozvržení
- rozvržení formuláře
- rozvržení výsledků
- rozvržení řazení.

### Výchozí rozvržení (default.php)

Toto rozvržení je velmi jednoduché. Pouze definuje strukturu, ve které
se zobrazí vyhledávací formulář a výsledky vyhledávání. Toto rozvržení také
odpovídá za načtení výchozího šablony stylů CSS pro Chytré vyhledávání, která se
nachází v `media/com_finder/css/finder.css`, takže ji možná budete chtít upravit
tak, aby načítala vlastní pravidla CSS pro Chytré vyhledávání.

### Rozvržení formuláře (default_form.php)

Toto rozvržení definuje kód potřebný pro správnou funkci vyhledávacího formuláře.
Rozvržení používá kód JavaScriptu, proto je třeba zachovat selektory, které
by se neměly měnit, pokud přesně nevíte, co děláte.

Metoda zobrazení `getFields` obsahuje několik skrytých polí, která jsou
vyžadována pro spolehlivé vyhledávání. Hledaný výraz je definován vstupním
polem s názvem „q“.

### Rozvržení výsledků (default_results.php)

Toto rozvržení vytváří seznam výsledků odpovídajících hledanému výrazu.
Zpracovává také stránkování a načítá rozvržení pro každý jednotlivý
výsledek vyhledávání.

### Rozvržení výsledku (default_result.php)

Toto je rozvržení používané k zobrazení jednoho výsledku.

### Rozvržení řazení (default_sorting.php)

Tato položka je přítomna pouze v případě, že je možnost *Zobrazit pole řazení*
nastavena na *Ano* a na kartě Pokročilé nastavení položky nabídky je vybráno jedno
nebo více dalších polí řazení.

*Přeložil openai.com*