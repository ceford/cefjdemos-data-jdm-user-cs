<!--
{
    "source": "https://docs.joomla.org/Smart_Search_Frequently_Asked_Questions",
    "title": "Nej\u010dast\u011bj\u0161\u00ed dotazy k chytr\u00e9mu vyhled\u00e1v\u00e1n\u00ed",
    "description": " ",
    "author": ""
}
-->

## Proč bych měl(a) používat chytré vyhledávání?

Technologie vyhledávání se od prvního vydání Joomly v průběhu let
značně zlepšila, a přesto se standardní základní komponenta vyhledávání
za tu dobu příliš nezměnila. Stále je velmi primitivní a postrádá
funkce vyhledávání, které uživatelé webu začali očekávat, zejména vzhledem
k rozšíření pokročilých vyhledávačů, jako je Google. Chytré vyhledávání
vám umožňuje začlenit některé z těchto pokročilejších funkcí vyhledávání
do vašich webových stránek.

## Proč vytvořit plugin chytrého vyhledávání?

Obecně platí, že pokud máte určitý typ obsahu, který není zpracováván
základními komponentami Joomly, a chcete návštěvníkům svých stránek
umožnit vyhledávání v tomto obsahu, budete muset napsat plugin chytrého
vyhledávání, který jej bude podporovat. Představme si například, že máte
komponentu, která ukládá informace o různých druzích živočichů. Komponenta
udržuje databázovou tabulku obsahující pole, jako jsou vědecký název,
lidový název, klasifikace a popis. Pak budete muset vytvořit plugin,
který indexátoru chytrého vyhledávání sdělí, jak indexovat data v této
tabulce. Kromě indexování jednotlivých slov a frází můžete také nechat
plugin přidat každý záznam do mapy obsahu, která by v tomto případě mohla
zahrnovat
<a href="https://en.wikipedia.org/wiki/Taxonomy_(biology)"
rel="nofollow noreferrer noopener">biologické klasifikace říše, kmene,
třídy, řádu a čeledi</a>. Mapy obsahu lze následně použít k filtrování
výsledků vyhledávání.

## Lze z rozbalovacích seznamů filtrů vybrat více uzlů?

Ano, samotné chytré vyhledávání to plně podporuje. Ve skutečnosti můžete
pro filtry navrhnout jakékoli uživatelské rozhraní, které uznáte za
vhodné. Stačí se podívat na kód obsažený ve standardním modulu a komponentě
pro front-end a uvidíte, jak to musíte provést.

## Mám rozsáhlý web. Mohu používat chytré vyhledávání?

Rozsáhlé weby mohou dát přednost specializovanému samostatnému vyhledávači,
například Solr, před čistě PHP implementací používanou chytrým
vyhledáváním. V této první iteraci pokročilého vyhledávání v Joomle je
pravděpodobné, že se objeví problémy související se škálováním a výkonem.
Při aktualizaci indexu při častých změnách obsahu také může docházet
k závodním podmínkám. Očekává se, že tyto problémy budou podrobněji
řešeny v budoucí verzi Joomly.

## Proč má chytré vyhledávání tolik tabulek?

Chytré vyhledávání přidává do instalace Joomly poměrně mnoho nových
tabulek, včetně 16 „mapovacích tabulek“. Tyto mapovací tabulky řeší
vztah M:N mezi hledanými výrazy a položkami obsahu, které je obsahují.
Teoreticky by těchto 16 tabulek bylo možné sloučit do jediné tabulky
a na malých webech by to mělo zanedbatelný dopad. Na větších webech by
však došlo k výraznému dopadu na výkon, protože mapovací tabulka by měla
velmi vysoký počet záznamů a aktualizace takto velké tabulky může být
časově náročná.

## Proč chytré vyhledávání využívá tolik místa na disku?

Udržování indexu hledaných výrazů vyžaduje značné množství místa na disku,
které se zvětšuje s počtem výrazů obsažených v položkách obsahu. Protože
se indexují také fráze, platí, že čím delší jsou fráze, tím více místa
na disku je potřeba. U chytrého vyhledávání v Joomle 2.5 byla maximální
délka fráze pevně stanovena na 3 výrazy jako rozumný kompromis mezi
použitelností vyhledávání a využitím místa na disku. Je pravděpodobné,
že v budoucí verzi chytrého vyhledávání půjde tento parametr upravovat.

## Proč nejsou záznamy v mapovacích tabulkách rovnoměrně rozloženy?

Možná je překvapivé, že počet záznamů v jednotlivých mapovacích tabulkách
není ani přibližně stejný. Nebyl by výkon při rovnoměrném rozložení lepší?
Ve skutečnosti ne, protože mezi výkonem vkládání a výkonem vyhledávání
při rovnoměrném rozložení existuje kompromis: rovnoměrné rozložení je
výhodné pro první z nich, ale nevýhodné pro druhé. Jedná se o oblast
průběžného výzkumu, přičemž počet tabulek a algoritmus rozložení se
mohou na základě zkušeností změnit.

## Proč existuje samostatný plugin obsahu chytrého vyhledávání?

Jedná se pouze o praktické řešení, které usnadňuje povolení nebo zakázání
všech pluginů chytrého vyhledávání jedinou operací. To bylo považováno
za žádoucí, protože chytré vyhledávání není v Joomle 2.5 ve výchozím
nastavení povoleno.

## Proč pluginy chytrého vyhledávání používají samostatné události, například *onFinderContentAfterSave*?

Chytré vyhledávání používá vlastní události, jako je onFinderContentAfterSave,
namísto obecného ekvivalentu onContentAfterSave, čistě z praktických
důvodů, aby bylo snadné povolit nebo zakázat indexování chytrým
vyhledáváním povolením či zakázáním jediného pluginu.

## Proč není Smart Search ve výchozím nastavení povoleno v Joomla 2.5 a Joomla 3.x?

Protože Joomla 2.5 je poslední verzí řady 1.x/2.x, musí zachovávat
vysokou míru zpětné kompatibility s předchozí verzí této řady. Smart
Search je zcela nová funkce a nijak se nepodobá běžné komponentě
vyhledávání v této ani v předchozích verzích, proto bylo považováno za
důležité, aby uživatelé, kteří provádějí upgrade z těchto starších verzí,
nebyli nuceni měnit způsob, jakým vyhledávání na jejich webech funguje.
Aktivace Smart Search by se skutečně měla provádět po pečlivém zvážení.

## Proč neexistuje API vyhledávání?

Hlavním cílem aktuální verze Smart Search bylo přesunout kód ze staré
komponenty JXtended Finder do nejnovější verze Joomla. Vzhledem k tomu,
že tento kód byl již považován za stabilní a časové okno pro jeho
přenesení bylo krátké, bylo rozhodnuto, že rozsáhlejší přepracování
Finderu nespadá do rozsahu vydání Joomla 2.5. Kód proto používá zásuvné
moduly, aby se zabránilo jakýmkoli změnám v kódu jádra CMS, namísto
vytvoření řádného API vyhledávání. V budoucí iteraci Joomla se budeme
snažit takové API vytvořit.

## Podporuje Smart Search fasetové vyhledávání?

Ano. Pokročilé vyhledávání dostupné ze stránky s výsledky vyhledávání a
modul Smart Search poskytují příklad, jak filtrovat výsledky vyhledávání
a vytvořit tak fasetové vyhledávání. Nic vám nebrání vytvořit vlastní
varianty těchto základních principů. Jednoduché rozevírací seznamy můžete
například upravit tak, aby umožňovaly více výběrů, nebo je můžete nahradit
polem zaškrtávacích políček.

## Proč nejsou podporována vyhledávání se zástupnými znaky?

Staré vyhledávání Joomla používalo velmi primitivní metodu vyhledávání,
která se spoléhala na vyhledávání FULLTEXT poskytované databází. Bylo to
velmi neefektivní, ale poskytovalo to jednoduchý způsob zpracování dotazů
se zástupnými znaky. Smart Search poskytuje funkci automatického
doplňování, která je v podstatě vyhledáváním se zástupnými znaky mezi
termíny v indexu, ale úplné vyhledávání se zástupnými znaky není
podporováno kvůli možnosti přetížení serveru v případě zneužití této
funkce. Ve většině případů se vyhledávání se zástupnými znaky používá
pro zohlednění variant hledaného výrazu. Například vyhledání výrazu
*juggl\** za účelem nalezení odkazů na *juggling* i *juggler*. Smart
Search se snaží eliminovat potřebu vyhledávání se zástupnými znaky tím,
že podporuje stemming slov, při kterém jsou slova se stejným kořenem
považována za ekvivalentní. Vyhledání výrazu *juggler* tak nalezne také
výskyty výrazu *juggling*, aniž by bylo nutné použít zástupné znaky.

## Lze Smart Search používat na vícejazyčných webech?

Ano, stále však existují některé problémy, které je třeba vyřešit,
zejména pokud jde o podporu asijských jazyků.

- Aby byl obsah správně indexován, musíte zajistit, že veškerý obsah je
  platný UTF-8.
- Funkce *Měli jste na mysli?* používá funkci Soundex k nalezení
  foneticky podobných vyhledávacích frází. Soundex však nefunguje dobře
  pro neanglické jazyky a v mnoha jazycích nefunguje vůbec. V současnosti
  zkoumáme alternativní metody poskytování této funkce.

Pokud používáte Smart Search na vícejazyčném webu a narazíte na nějaké
problémy, nahlaste je prosím v systému pro sledování chyb, abychom lépe
porozuměli problémům, které je třeba vyřešit.

## Budou zásuvné moduly Finderu *jXTended* fungovat se Smart Search?

Ne. Zásuvné moduly Finderu budete muset aktualizovat, aby fungovaly se
Smart Search. Provedení změn by však nemělo být obtížné a ve většině
případů povede k výraznému zmenšení množství kódu. Pokud se podíváte na
aktuální zásuvné moduly Smart Search, měli byste zjistit, že aktualizace
zásuvného modulu Finderu je poměrně jednoduchá.

*Přeložil openai.com*

