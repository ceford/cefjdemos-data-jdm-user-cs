<!--
{
    "source": "https://docs.joomla.org/Smart_Search_content_change_test_plan",
    "title": "Pl\u00e1n testov\u00e1n\u00ed chytr\u00e9ho vyhled\u00e1v\u00e1n\u00ed",
    "description": " ",
    "author": ""
}
-->

Následuje stručný plán testování pokrývající (především) aktualizaci
indexu chytrého vyhledávání při různých typech aktualizací obsahu.

Chytré vyhledávání je třeba otestovat pro každý z podporovaných
základních typů obsahu. Jedná se o:

- Články
- Kategorie
- Kontakty
- Informační kanály
- Webové odkazy

U každého z výše uvedených typů obsahu je třeba otestovat následující:

## Změny textu

Změna různých textových polí v položce obsahu by měla změnit
vyhledávací výrazy v indexu (s jednou významnou výjimkou popsanou níže).
Není třeba testovat všechna textová pole pro daný typ obsahu, protože pokud
to funguje u jednoho, bude to fungovat u všech. Stačí tedy vybrat jedno
pole pro každý typ obsahu. Pro základní komponenty se indexují následující
textová pole:

- Články
  - Titulek
  - Alias
  - Text článku
  - Popis metadat
  - Klíčová slova metadat
  - Autor metadat
  - Autor
  - Alias autora
- Kategorie
  - Titulek
  - Alias
  - Popis
  - Odkaz ??? (nejsem si jistý, zda takové pole existuje)
  - Popis metadat
  - Klíčová slova metadat
  - Autor metadat
  - Autor
- Kontakty
  - Jméno
  - Alias
  - Jméno propojeného uživatele
  - Další informace
  - Pozice (pokud je povolena v nastaveních)
  - Adresa (pokud je povolena v nastaveních)
  - Město (pokud je povoleno v nastaveních)
  - Region (pokud je povolen v nastaveních)
  - Země (pokud je povolena v nastaveních)
  - PSČ (pokud je povoleno v nastaveních)
  - Telefon (pokud je povolen v nastaveních)
  - Fax (pokud je povolen v nastaveních)
  - E-mail (pokud je povolen v nastaveních)
  - Mobilní telefon (pokud je povolen v nastaveních)
  - Webová stránka (pokud je povolena v nastaveních)
- Informační kanály
  - Titulek
  - Alias
  - Odkaz
  - Popis metadat
  - Klíčová slova metadat
  - Autor metadat
  - Autor
  - Alias autora
- Webové odkazy
  - Titulek
  - Alias
  - URL
  - Popis
  - Popis metadat
  - Klíčová slova metadat
  - Autor metadat
  - Autor
  - Alias autora

Pro test jednoduše přidejte do většího množství běžného textu a poblíž jeho
začátku náhodný řetězec, například „xyz“, a poté zkuste tento výraz
vyhledat na frontendu.

- váš náhodný řetězec by se měl při psaní zobrazit v seznamu automatického
  doplňování.
- váš náhodný řetězec by se měl v seznamu automatického doplňování zobrazit
  třikrát.
  - samostatně
  - společně s následujícím slovem
  - společně s následujícími 2 slovy
- položka obsahu obsahující váš náhodný řetězec by se měla zobrazit
  v seznamu výsledků vyhledávání.
- váš náhodný řetězec by měl být ve výsledcích vyhledávání zvýrazněn,
  pokud jste jej zadali poblíž začátku textu (protože text ve výsledcích
  vyhledávání je zkrácen).

Odstraňte náhodný řetězec z textu: Tím by se měly z indexu odstranit
3 vyhledávací výrazy/fráze. Vyhledávání kteréhokoli ze 3 vyhledávacích
výrazů by nemělo vrátit žádné výsledky vyhledávání.

Odstraňte položku obsahu: Tím se z indexu odstraní všechny vyhledávací
výrazy/fráze použité v položce obsahu, s výjimkou případů, kdy se tyto
vyhledávací výrazy/fráze stále používají v jiných položkách
obsahu.<sup>[\[1\]](#cite_note-1)</sup>

Odstraněná položka obsahu by se neměla objevit v žádném seznamu výsledků
vyhledávání.

## Změny stavu položky obsahu

Pomocí chytrého vyhledávání vyhledejte položku obsahu požadovaného typu.
Poté proveďte tyto testy:

- Přesuňte položku do koše a vyhledávání zopakujte. Položka by se již
  ve výsledcích vyhledávání neměla zobrazit.
- Položku znovu publikujte a vyhledávání zopakujte. Položka by se měla
  ve výsledcích vyhledávání znovu zobrazit.
- Zrušte publikování položky a vyhledávání zopakujte. Položka by se již
  ve výsledcích vyhledávání neměla zobrazit.
- Archivujte položku a vyhledávání zopakujte. Položka by se měla
  ve výsledcích vyhledávání znovu zobrazit.

## Změny mapy obsahu (taxonomie)

Ačkoli jsou změny kategorie zvláštním případem změn mapy obsahu, je třeba
také otestovat větve mapy obsahu, které nejsou kategoriemi, protože změny
kategorií využívají odlišný kód. Následující pole, která nejsou kategoriemi,
podléhají v základních komponentách mapám obsahu:

- Články
  - Autor
  - Kategorie
  - Jazyk
- Kontakty
  - Kategorie
  - Země
  - Jazyk
  - Region
- Informační kanály
  - Kategorie
  - Jazyk
- Webové odkazy
  - Kategorie
  - Jazyk

Z výše uvedených vyberte jedno pole (pokud funguje jedno, budou pro daný
typ obsahu fungovat všechna), které odpovídá typu obsahu, a ověřte, že:

- změna pole způsobí, že se položka zobrazí ve vyhledávání při použití
  příslušného rozbalovacího seznamu (v rozšířeném vyhledávání) pro pole,
  které jste změnili.
  <sup>[\[2\]](#cite_note-2)</sup>
- položka obsahu se nezobrazí ve vyhledávání při použití staré hodnoty
  daného pole.

Odstraňte položku obsahu a ověřte, že se již nezobrazuje ve výsledcích
vyhledávání při použití příslušného rozbalovacího filtru. Upozorňujeme,
že se **neočekává**, že nepoužívaný uzel bude odstraněn z příslušného
rozbalovacího filtru. <sup>[\[3\]](#cite_note-3)</sup>

## Změny stavu kategorií

Změna stavu kategorie, do které položka patří, by měla
aktualizovat index této položky. Kromě toho by měla index této položky
aktualizovat také změna stavu nadřazené kategorie kategorie, do které
položka patří. Pro testování vyhledejte nebo vytvořte položku s touto
strukturou:

    Kategorie A obsahující Kategorii A.1 obsahující položku obsahu

Změňte stav Kategorie A.1 a proveďte následující testy:

- Přesuňte Kategorii A.1 do koše a zopakujte hledání. Položka by se již
  neměla zobrazovat ve výsledcích hledání.
- Znovu publikujte Kategorii A.1 a zopakujte hledání. Položka by se měla
  znovu zobrazit ve výsledcích hledání.
- Zrušte publikování Kategorie A.1 a zopakujte hledání. Položka by se již
  neměla zobrazovat ve výsledcích hledání.
- Archivujte Kategorii A.1 a zopakujte hledání. Položka by se měla znovu
  zobrazit ve výsledcích hledání.

Obnovte Kategorii A.1 a poté změňte stav Kategorie A. Proveďte
následující testy:

- Přesuňte Kategorii A do koše a zopakujte hledání. Položka by se již
  neměla zobrazovat ve výsledcích hledání.
- Znovu publikujte Kategorii A a zopakujte hledání. Položka by se měla
  znovu zobrazit ve výsledcích hledání.
- Zrušte publikování Kategorie A a zopakujte hledání. Položka by se již
  neměla zobrazovat ve výsledcích hledání.
- Archivujte Kategorii A a zopakujte hledání. Položka by se měla znovu
  zobrazit ve výsledcích hledání.

## Změny úrovně přístupu k položce obsahu

Změňte úroveň přístupu k položce obsahu na takovou, kterou by uživatel
front-endu neměl mít možnost zobrazit.

- Zkontrolujte, že se položka obsahu nezobrazuje v seznamech výsledků hledání.

Změňte úroveň přístupu zpět na takovou, kterou by uživatel front-endu
měl mít možnost zobrazit.

- Zkontrolujte, že se položka obsahu nyní zobrazuje v seznamech výsledků hledání.

Vezměte na vědomí, že hledané výrazy v položce obsahu se budou stále
zobrazovat v seznamu automatického doplňování, i když uživatel nemá k
samotné položce obsahu přístup. Jedná se o očekávané chování, ačkoli
bychom se tím možná měli zabývat. <sup>[\[4\]](#cite_note-4)</sup>

## Změny úrovně přístupu ke kategorii

Změna úrovně přístupu ke kategorii, do které položka patří, by měla
aktualizovat index této položky. Kromě toho by měla index této položky
aktualizovat také změna úrovně přístupu k nadřazené kategorii kategorie,
do které položka patří. Pro testování vyhledejte nebo vytvořte položku s
touto strukturou:

    Kategorie A obsahující Kategorii A.1 obsahující položku obsahu

Proveďte následující testy:

- Změňte úroveň přístupu Kategorie A.1 na takovou, kterou by uživatel
  front-endu neměl mít možnost zobrazit.
  Zkontrolujte, že se položka obsahu nezobrazuje v seznamech výsledků hledání.
- Změňte úroveň přístupu Kategorie A.1 zpět na takovou, kterou by
  uživatel front-endu měl mít možnost zobrazit.
  Zkontrolujte, že se položka obsahu nyní zobrazuje v seznamech výsledků hledání.
- Změňte úroveň přístupu Kategorie A na takovou, kterou by uživatel
  front-endu neměl mít možnost zobrazit.
  Zkontrolujte, že se položka obsahu nezobrazuje v seznamech výsledků hledání.
- Změňte úroveň přístupu Kategorie A zpět na takovou, kterou by
  uživatel front-endu měl mít možnost zobrazit.
  Zkontrolujte, že se položka obsahu nyní zobrazuje v seznamech výsledků hledání.

## Změny stavu chytrého vyhledávání

Na obrazovce Správce → Komponenty → Chytré vyhledávání → Mapy obsahu
je možné změnit stav publikování/zrušení publikování větví a uzlů map
obsahu. Měly by být provedeny následující testy:

- Zrušte publikování větve mapy obsahu (např. Autor).
  Zkontrolujte, že rozevírací nabídka filtru pro tuto větev již není
  v rozšířeném hledání viditelná.
- Zrušte publikování uzlu mapy obsahu (v rámci publikované větve). Například
  „Zvířata“ ve větvi „Kategorie“.
  Zkontrolujte, že uzel není uveden v rozevírací nabídce filtru pro danou větev
  v rozšířeném hledání.

Na obrazovce Správce → Komponenty → Chytré vyhledávání → Indexovaný obsah
proveďte následující test:

- Zrušte publikování položky obsahu.
  Zkontrolujte, že se položka obsahu již nezobrazuje ve výsledcích hledání.

Na obrazovce Správce → Rozšíření → Správce zásuvných modulů proveďte
následující test:

- Nastavte filtr „Vyberte typ“ na hodnotu „finder“ nebo „smart search“.
- Vyberte jeden ze zásuvných modulů typu obsahu a zrušte jeho publikování.
  Všechna data pro daný typ obsahu by měla být z indexu odstraněna.

Poznámka: Pokud zásuvný modul znovu publikujete, data se do indexu
znovu nepřidají. Jedná se o očekávané chování. Aby se data vrátila,
budete muset indexátor spustit znovu.

*Přeložil openai.com*