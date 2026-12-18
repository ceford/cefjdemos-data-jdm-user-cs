<!--
{
    "source": "https://docs.joomla.org/Using_A_Sitemap",
    "title": "Pou\u017e\u00edv\u00e1n\u00ed mapy webu",
    "description": " ",
    "author": ""
}
-->

## Používání mapy webu

Ačkoli vyhledávače obvykle dokážou najít vaše stránky podle toho, jak
jsou odkazovány z jiných míst na internetu, je dobrým zvykem vytvořit
mapu webu, která vyhledávacím „robotům“ poskytne seznam stránek na vašem
webu – představte si ji jako mapu, která pomůže najít veškerý obsah na
vašem webu. Mapy webu nejsou důležité pouze pro vyhledávače, ale jsou
také velmi užitečné pro osoby se zdravotním postižením, které mohou
potřebovat jednoduché rozhraní pro zobrazení struktury vašeho webu a
pohyb po webu bez použití jeho nabídkových struktur. <a href="https://www.w3.org/TR/WCAG20-TECHS/G63.html"
rel="nofollow noreferrer noopener">Poznámka pracovní skupiny W3C k
mapám webu</a>

Mapa webu slouží k několika účelům:

- Poskytuje strukturovaný seznam s přehledem veškerého obsahu na vašem
  webu
- Umožňuje návštěvníkovi rychle získat přehled o struktuře vašeho webu
- Poskytuje alternativní způsob navigace na vašem webu bez
  potřeby složitých nabídkových struktur
- Poskytuje vyhledávačům možnost najít obsah, který nemusí být dostupný
  prostřednictvím vašich nabídkových struktur (např. vstupní stránky)

### Typy map webu

Je možné poskytovat mapy webu pro konkrétní typy informací,
včetně:

- Videa <a href="https://support.google.com/webmasters/answer/80471"
  rel="nofollow noreferrer noopener">Nápověda Google k mapám webu pro
  videa</a>
- Obrázky <a
  href="https://support.google.com/webmasters/answer/answer.py?answer=178636"
]  rel="nofollow noreferrer noopener">Nápověda Google k mapám webu pro
  obrázky</a>
- Zprávy <a href="https://support.google.com/news/publisher/answer/75717"
  rel="nofollow noreferrer noopener">Nápověda Google k mapám webu pro
  zprávy</a>
- Mezinárodní obsah <a
  href="https://support.google.com/webmasters/answer/2620865?hl=en&amp;ref_topic=2370587"
  rel="nofollow noreferrer noopener">Nápověda Google k mezinárodním
  mapám webu</a>

Tyto specializované mapy webu umožňují poskytovat informace týkající se
konkrétního typu média – například pomocí mapy webu pro videa můžete
poskytnout informace o délce, kategorii a vhodnosti pro rodiny; pomocí
map webu pro obrázky můžete určit námět obrázku, licenci k jeho použití
a typ obrázku.

### Vytvoření mapy webu

Na statickém webu spočívá vytvoření mapy webu jednoduše v ručním
vytvoření souboru XML pomocí příslušných standardů a jeho uložení jako
souboru XML. Na dynamickém webu, kde se obsah pravidelně mění, to však
není skutečně možné – museli byste soubor mapy webu ručně aktualizovat
pokaždé, když přidáte nový obsah!

Z tohoto důvodu je v adresáři rozšíření Joomla Extensions Directory k
dispozici několik rozšíření pro mapy webu (<a
href="https://extensions.joomla.org/category/structure-a-navigation/site-map"
rel="noreferrer noopener">kategorie map webu v adresáři Joomla
Extensions Directory</a>), která umožňují dynamicky vytvořit mapu webu
splňující standardy map webu očekávané vyhledávači.
<a href="https://www.sitemaps.org/"
rel="nofollow noreferrer noopener">Protokol map webu</a>

Většina těchto rozšíření funguje tak, že vyberete položky nabídky, které
chcete zahrnout do mapy webu, a určíte, jak často se mění (viz Frekvence
aktualizací). Do mapy je také možné zahrnout podstránky těchto položek
nabídky (například položka nabídky může vést na stránku blogu kategorie,
ale vy chcete všechny články zobrazené na této stránce zobrazit jako
samostatné položky – jiným příkladem může být položka nabídky odkazující
na stránku kategorie obchodu, přičemž v mapě webu chcete uvést kategorii
a poté každý produkt v ní jako samostatný odkaz).

### Frekvence aktualizací

Ačkoli můžete v mapě webu ručně určit, jak často by měli roboti
vyhledávačů navštěvovat váš web, většina vyhledávačů má vestavěné
systémy, které automaticky upravují frekvenci opakovaných návštěv podle
toho, jak často se daná stránka změnila.

Pokud například řeknete robotům vyhledávače, aby vaši stránku navštěvovali
denně, ale při návštěvě stránky se po dobu jednoho týdne nic nezměnilo,
může frekvenci opakovaných návštěv odpovídajícím způsobem upravit a
nevracet se tak často, jak jste uvedli. V případě potřeby můžete
prostřednictvím různých portálů pro webmastery požádat o změnu frekvence
opakovaných návštěv.

Z toho tedy vyplývá, že pokud máte obsah, který se pravidelně mění,
bude váš web procházen roboty častěji – obsah tak bude indexován rychleji
než na webech, které se často nemění.

Obecně je rozumné nastavit statické stránky k procházení méně často než
stránky, které se pravidelně mění. Například u statického textového
článku lze nastavit frekvenci aktualizací na jednou měsíčně, zatímco u
blogu nebo stránky se zprávami lze nastavit frekvenci aktualizací na
jednou denně nebo jednou týdně podle toho, jak často přidáváte nový obsah.

### HTML mapy webu

HTML mapa webu je v podstatě obsah vašeho webu, který můžete
zpřístupnit jeho návštěvníkům. Slouží ke dvěma účelům:

1.  Poskytuje místo, odkud mohou návštěvníci snadno přejít k libovolnému
    obsahu na vašem webu, i když k němu nemusí být snadné získat přístup
    pomocí jiných navigačních prvků webu
2.  Poskytuje centralizované úložiště odkazů na obsah vašeho webu, které
    mohou vyhledávače snadno indexovat
3.  Umožňuje uživatelům se zdravotním postižením rychle procházet váš
    web pomocí jednoduchého seznamu odkazů namísto složitých nabídek

Mapa webu by měla přinejmenším odkazovat na hlavní části a stránky
vašeho webu, ale čím podrobnější bude, tím lépe.

K dispozici jsou dříve zmíněná rozšíření, která automaticky vytvářejí mapy webu
na základě obsahu Joomla.

### XML mapy webu

XML mapy webu představují snadný způsob, jak mohou správci webů informovat vyhledávače
o nových i stávajících stránkách na svých webech, které jsou k dispozici
pro procházení. Ve své nejjednodušší podobě je mapa webu soubor XML, který obsahuje seznam adres URL
webu spolu s dalšími metadaty o každé adrese URL (kdy byla
naposledy aktualizována, jak často se obvykle mění a jak důležitá je
ve vztahu k ostatním adresám URL na webu), aby vyhledávače mohly web
procházet inteligentněji.

Použití protokolu Sitemap nezaručuje, že webové stránky budou
zahrnuty do vyhledávačů, ale poskytuje prohledávačům webu vodítka, aby
váš web procházely efektivněji.

1.  XML mapa webu poskytuje seznam odkazů na obsah vašeho webu,
    který mohou vyhledávače snadno indexovat
2.  Je možné vytvořit specifické XML mapy webu pro Zprávy, mobilní
    adresy URL, obrázky a videa

K dispozici jsou rozšíření, která automaticky vytvářejí XML mapy webu
na základě obsahu Joomla.

*Přeložil openai.com*