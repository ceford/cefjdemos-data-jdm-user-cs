<!--
{
    "source": "https://docs.joomla.org/J6.x:_Article_Metadata",
    "title": "\u010cl\u00e1nek: \u00dapravy \u2013 metadata",
    "description": " ",
    "author": ""
}
-->

## Úvod

Metadata jsou informace o webové stránce obsažené v její první části mezi
značkami `<head>...</head>`. Většinu těchto informací návštěvníci webu nevidí,
ale používají je vyhledávače k poskytování vhodných výsledků vyhledávání. Proto
je ve vašem zájmu používat informativní metadata.

Některé položky metadat poskytuje používaná šablona a nemusíte je nastavovat
sami. Mezi běžné příklady patří:

```html
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <meta name="generator" content="Joomla! - Open Source Content Management">
```

Existují i jiné formy metadat, například Open Graph Data používaná Facebookem,
a schémata používaná k popisu konkrétních typů stránek, jako jsou Osoba, Místo
nebo Produkt. Těmi se zde nezabýváme.

Položkami metadat, které jsou často opomíjeny, jsou **Název** stránky, jenž se
nachází mezi značkami `<title>...</title>` v části `<head>` stránky, a
**Popis** stránky, který se nachází mezi značkami `<meta>`, ale nemusí být
uveden. Těm se věnujeme zde.

## Název stránky

Název článku je vyžadován pro každou novou stránku. Několik pokynů a tipů pro
sestavování dobrých názvů z webu Mozilla Developer Network:

>* Vyhněte se názvům o jednom nebo dvou slovech. Použijte popisnou frázi nebo dvojici pojmu a jeho definice pro stránky typu slovníku či referenční stránky.
>* Vyhledávače obvykle zobrazují přibližně prvních 55–60 znaků názvu stránky. Text za touto hranicí může být vynechán, proto se snažte, aby názvy nebyly delší. Pokud musíte použít delší název, zajistěte, aby jeho důležité části byly na začátku a aby v části názvu, která bude pravděpodobně vynechána, nebylo nic zásadního.
>* Nepoužívejte „shluky klíčových slov“. Pokud je váš název pouze seznamem slov, algoritmy často snižují pozici vaší stránky ve výsledcích vyhledávání.
>* Snažte se, aby byly vaše názvy v rámci vlastního webu co nejunikátnější. Duplicitní nebo téměř duplicitní názvy mohou přispívat k nepřesným výsledkům vyhledávání.

Další doporučení od společnosti Google:

>- Určete pro každou stránku jedinečný název
>- Název by měl popisovat obsah stránky a být stručný
>- Vyhněte se nahromadění klíčových slov (opakovanému používání podobných slov jako „Foobar,
  foo bar, foobars, foo bars“)
>- Vyhněte se používání obecných názvů – každá stránka by měla mít jedinečný název,
  ideálně dynamicky aktualizovaný podle zobrazovaného obsahu
>- Značku zahrňte do názvů, ale učiňte tak stručně a v souvislosti s poskytovaným obsahem

Existují různé nástroje pro webmastery, které lze použít ke zjištění, zda
jsou vaše záznamy v konkrétním vyhledávači problematické – vždy se vyplatí
věnovat jim pozornost a případné problémy opravit. Jeden z příkladů:

[Článek podpory Google o používání názvů webových stránek](http://support.google.com/webmasters/bin/answer.py?hl=en&amp;answer=35624)

### Priority názvu stránky

V Joomla se metadata Název stránky použitá v hlavičce a zobrazená na kartě
prohlížeče odvozují z jednoho z následujících zdrojů v uvedeném pořadí:

1. Položka nabídky > Zobrazení stránky > Název stránky v prohlížeči (pokud je ve formuláři nastaven)
2. Článek > Možnosti > Název stránky v prohlížeči (pokud je ve formuláři nastaven)
3. Název článku (u samostatného článku bez položky nabídky)
4. Název položky nabídky (u složené stránky, jako jsou *Doporučené články*
nebo *Blog kategorie*)

Proto je třeba věnovat určitou pozornost sestavování dobrých popisných názvů
a názvů stránek pro články i položky nabídky.

## Popis stránky

*Meta popis* článku je pole na kartě *Publikování* ve formuláři pro zadávání
údajů článku:

![Karta publikování ve formuláři pro úpravu článku](../../../cs/images/articles/article-metadata/01-articles-edit-publishing-tab.png)

Pokud není uveden popis metadat článku, použije se popis metadat položky nabídky
samostatného článku, pokud je nastaven. Pokud není uveden popis metadat položky
nabídky, použije se globální popis metadat webu, pokud je nastaven. V opačném
případě se pole popisu metadat vynechá.

Google doporučuje následující, abyste z indexování ve vyhledávačích získali co
nejvíce:

>- Zajistěte, aby každá stránka měla jedinečné a relevantní meta popisy
>- Zajistěte, abyste metadata použili také pro stránky se seznamy (např. rozvržení blogu a seznamu)
  kromě jednotlivých článků – na webech Joomla! se na to často zapomíná
>- Pokud je to relevantní, uveďte faktické informace (např. články na blogu mohou
  obsahovat autora, produkty mohou obsahovat cenu nebo výrobce)
>- Zvažte použití automaticky generovaných metadat – ujistěte se však, že jsou
  relevantní, čitelná a přesná.
>- Popisy by měly být popisné!

Další zdroj:

[Článek podpory Google o používání metadat](http://support.google.com/webmasters/bin/answer.py?hl=en&amp;answer=35624)

## Klíčová slova

Kdysi vyhledávače používaly klíčová slova ke klasifikaci obsahu. Autoři proto
do metadat klíčových slov vkládali obrovské množství klíčových slov v naději,
že zvýší své hodnocení SEO. Google v reakci na to přestal klíčová slova pro
účely hodnocení používat. Vyhledejte na webu rady a najdete zdroje, které
říkají, že se tím nemáte zabývat, i jiné, podle nichž mají stále význam.

Klíčová slova jádro Joomla nepoužívá. Pokud si nejste jisti, nemusíte se tím
zabývat.

## Roboti

Výchozí hodnota *Použít globální* nevkládá do hlavičky HTML stránky metaznačku.
Ostatní hodnoty ji vkládají. V kořenovém adresáři webu Joomla se nachází soubor `robots.txt`.
Chcete-li řídit roboty, měli byste si tento soubor přečíst. Obsahuje vysvětlení,
jak jej používat.

## Autor

Můžete zadat oficiální jméno autora, které se zobrazí jako metadata.

## Práva

Můžete zadat upozornění na autorská práva, které se zobrazí jako metadata.

## Příklad metadat

Takto vypadají metadata ve zdrojovém zobrazení článku:
Zde je příklad obsahu `<head>` po vyplnění všech polí metadat:

```html
    <meta charset="utf-8">
    <meta name="rights" content="Charles Darwin © 1859">
    <meta name="author" content="Charles Darwin">
    <meta name="robots" content="noindex, nofollow">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <meta name="description" content="Publicity for The Origin of Species.">
    <meta name="generator" content="Joomla! - Open Source Content Management">
    <title>Publicity</title>
```

Všimněte si, že výstupní pole klíčových slov chybí.

*Přeložil openai.com*