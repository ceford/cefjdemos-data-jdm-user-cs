<!--
{
    "source": "https://docs.joomla.org/Cache",
    "title": "Mezipam\u011b\u0165",
    "description": " ",
    "author": ""
}
-->

## Pro administrátory

Joomla vám jako administrátorovi umožňuje ukládat části webu do mezipaměti. Můžete zvolit ukládání celých webových stránek nebo pouze jejich částí. Tato příručka vysvětluje jak.

Na webové stránce Joomly lze ukládat do mezipaměti 3 věci:

1.  Celou stránku samotnou – mezipaměť stránek
2.  Výstup komponenty Joomly pro danou webovou stránku – známý jako mezipaměť zobrazení
3.  Výstup modulů zobrazených na dané stránce – známý jako mezipaměť modulů

K dispozici máte řadu nastavení mezipaměti, která umožňují řídit, co se ukládá do mezipaměti:

1.  Systémový plugin „Systém – Mezipaměť stránek“
2.  Globální konfigurace, karta Systém, Nastavení mezipaměti. Zde lze nastavit možnost Systémová mezipaměť na:
    - VYPNUTO – Ukládání do mezipaměti je zakázáno
    - ZAPNUTO – Konzervativní ukládání do mezipaměti
    - ZAPNUTO – Progresivní ukládání do mezipaměti
3.  Mnoho modulů má ve svých možnostech kartu Rozšířené, ve které lze Ukládání do mezipaměti nastavit na *Použít globální nastavení* nebo *Bez ukládání do mezipaměti*

Jak je popsáno níže, existují také pravidla pro ukládání do mezipaměti, která jsou implementována v kódu Joomly a nad kterými nemáte žádnou kontrolu.

Mezipaměť můžete vymazat prostřednictvím nabídky Administrace → Systém → Vymazat mezipaměť. Obecně si můžete představit, že Joomla má 3 úrovně mezipaměti, které se postupně stávají agresivnějšími:

1.  Konzervativní ukládání do mezipaměti
2.  Progresivní ukládání do mezipaměti
3.  Ukládání stránek do mezipaměti

Kromě toho mohou vývojáři Joomly využívat funkce mezipaměti k ukládání výsledků databázových dotazů, například pro zvýšení odezvy webu, ale to nespadá do možností administrátora.

## Ukládání stránek do mezipaměti

Chcete-li tuto funkci zapnout, přejděte do nabídky Administrace → Rozšíření → Pluginy. Poté vyhledejte plugin Systém – Mezipaměť stránek a povolte jej. To znamená, že stránky webu se nyní budou ukládat do mezipaměti a při jejich opětovném vyžádání bude zobrazena stránka z mezipaměti, namísto jejího vygenerování Joomlou z informací v databázi. Stránka z mezipaměti se bude zobrazovat, dokud nevyprší její platnost – jak je definováno parametrem *Doba uložení do mezipaměti* v nabídce Administrace → Globální konfigurace → karta Systém → Nastavení mezipaměti.

Pokud tuto stránku čtete jako návod a chcete otestovat ukládání stránek do mezipaměti, je nejlepší nastavit v globální konfiguraci mezipaměť takto:

- Obslužný program mezipaměti – Soubor
- Cesta ke složce mezipaměti – ponechte prázdné
- Doba uložení do mezipaměti – 15 (výchozí hodnota 15 minut)
- Ukládání do mezipaměti specifické pro platformu – Ne
- Systémová mezipaměť – VYPNUTO – Ukládání do mezipaměti je zakázáno

Chcete-li ověřit, že ukládání stránek do mezipaměti funguje, přejděte na stránku webu, která zobrazuje článek. Po zobrazení této stránky byste měli v systému souborů najít adresář `cache/page` se souborem, jehož název vypadá jako `xxx-cache-page-yyy.php`, kde xxx a yyy jsou dlouhé hashovací řetězce. Joomla musí ukládat samostatné stránky mezipaměti pro různé URL, takže druhý řetězec hexadecimálních číslic je hashem URL webové stránky, aby byl název souboru pro danou stránku jedinečný.

Poté pomocí funkcí administrace změňte text tohoto článku a znovu zobrazte webovou stránku. Měli byste vidět verzi uloženou v mezipaměti, nikoli upravený text.

Změna článku (nebo jiné položky Joomly) nevymaže mezipaměť stránky pro webovou stránku či stránky, na kterých je tento článek zobrazen. Chcete-li vymazat mezipaměť stránky, přejděte do nabídky Administrace → Systém → Vymazat mezipaměť. Zaškrtněte políčko vedle *Skupiny mezipaměti* s názvem „page“ a stiskněte tlačítko Smazat. Po opětovném zobrazení webové stránky by se nyní měl zobrazit upravený text.

Pokud váš web obsahuje funkci, jako je nákupní košík, způsobí použití ukládání stránek do mezipaměti problémy, protože stránky musí zobrazovat, co již zákazník vybral, namísto zobrazení stránky z mezipaměti, která je společná pro všechny. Plugin Systém – Mezipaměť stránek však můžete nakonfigurovat tak, aby vyloučil z ukládání do mezipaměti konkrétní položky nabídky nebo konkrétní URL a rozsahy URL (na kartě Rozšířené), takže se budou ukládat do mezipaměti pouze skutečně statické stránky.

## Konzervativní ukládání do mezipaměti

Pomocí konzervativního ukládání do mezipaměti můžete ukládat do mezipaměti výstup View z komponent a výstup modulů, které ukládání do mezipaměti umožňují. Upozorňujeme však, že to bude fungovat pouze na stránkách, které nejsou ukládány do mezipaměti pomocí mezipaměti stránek. U těchto stránek se ukládá do mezipaměti celá webová stránka a konzervativní ukládání do mezipaměti se vůbec nezohledňuje.

Konzervativní ukládání do mezipaměti zapnete takto:

1. Přejděte do Administrátor → Systém → Globální konfigurace → karta Systém a v části Nastavení mezipaměti nastavte položku Systémová mezipaměť na ZAPNUTO – konzervativní ukládání do mezipaměti
2. Přejděte do Administrátor → Rozšíření → Moduly a vyberte moduly, které chcete ukládat do mezipaměti. Pokud daný modul ukládání do mezipaměti umožňuje, měli byste na kartě Rozšířené nastavit položku Ukládání do mezipaměti na

- Použít globální nastavení – tento modul bude ukládán do mezipaměti (globální volba byla nyní nastavena na konzervativní ukládání do mezipaměti)
- Bez ukládání do mezipaměti – tento modul nebude ukládán do mezipaměti.

(Upozorňujeme, že doba ukládání do mezipaměti v Globální konfiguraci se udává v minutách, zatímco doba ukládání do mezipaměti v nastavení modulu se udává v sekundách.)

Chcete-li ověřit, zda vše funguje, přejděte na své stránky, **ujistěte se, že jste odhlášeni**, a přejděte na webovou stránku, která zobrazuje článek. Zkontrolujte svůj souborový systém – měli byste najít složku `cache/com_content` obsahující soubor mezipaměti.

Najdete také další adresáře, například `cache/com_languages` (protože při zobrazení stránky se načítá aktuální jazyk, který bude rovněž uložen do mezipaměti), a také adresáře související s mezipamětí modulů, například `cache/com_modules`. Tyto adresáře vznikají v důsledku používání mezipaměti, které vývojáři naprogramovali v rámci aplikace Joomla.

Pokud daný článek upravíte a uložíte a poté obnovíte stránku webu, zjistíte, že web tentokrát zobrazuje aktualizovaný text. Je tomu tak proto, že při každém uložení úprav Joomla vymaže mezipaměť daného článku.

Fungování mezipaměti však můžete demonstrovat úpravou souboru mezipaměti v adresáři `cache/com_content` pomocí základního textového editoru. V editoru změňte jeden znak v textu článku v souboru mezipaměti a soubor uložte. Po obnovení webové stránky byste měli vidět změnu, kterou jste v souboru mezipaměti provedli.

Jak můžete vybrat, která zobrazení komponent se mají ukládat do mezipaměti a za jakých okolností? Bohužel to nelze. Určují to vývojáři komponent jádra Joomly a je to naprogramováno v kódu PHP komponenty. Kritéria se u jednotlivých komponent liší. Používaná kritéria však můžete snadno zjistit, protože u každé komponenty webu jsou naprogramována v souboru `DisplayController.php` na webu. Například v době této revize (Joomla verze 5) u komponenty Kontakty najdeme v souboru `components/com_contact/src/Controller/DisplayController.php`

```php
    public function display($cachable = false, $urlparams = [])
    {
        if ($this->app->getUserState('com_contact.contact.data') === null) {
            $cachable = true;
        }
```

To znamená, že zobrazení související s kontakty bude možné ukládat do mezipaměti, pokud neexistují data relace s klíčem com_contact.contact.data – což nastane v případě, že uživatel v rámci své relace zobrazil kontaktní formulář (například na stránce, na kterou odkazuje položka nabídky typu Kontakty → Jeden kontakt).

Ekvivalentní soubor pro články `components/com_content/src/Controller/DisplayController.php`
obsahuje:

```php
    public function display($cachable = false, $urlparams = false)
    {
        $cachable = true;

        /**
         * Set the default view name and format from the Request.
         * Note we are using a_id to avoid collisions with the router and the return page.
         * Frontend is a bit messier than the backend.
         */
        $id    = $this->input->getInt('a_id');
        $vName = $this->input->getCmd('view', 'categories');
        $this->input->set('view', $vName);

        $user = $this->app->getIdentity();

        if (
            $user->get('id')
            || ($this->input->getMethod() === 'POST'
            && (($vName === 'category' && $this->input->get('layout') !== 'blog') || $vName === 'archive'))
        ) {
            $cachable = false;
        }
```

Výraz `$user->get('id')` je pravdivý, pokud se jedná o přihlášeného uživatele.
To znamená, že články se u přihlášených uživatelů nikdy neukládají do mezipaměti. Následující výrazy se vztahují k dalším podmínkám, za kterých se ukládání do mezipaměti neprovádí, i když uživatel není přihlášen.

Tímto způsobem tedy můžete zjistit okolnosti, za kterých se ukládání do mezipaměti provádí, ale jejich změna se nedoporučuje. Ukládání modulů do mezipaměti můžete také demonstrovat pomocí modulu Drobečková navigace Joomla. Zajistěte, aby byl zobrazen na určité pozici modulu na webové stránce, nastavte jeho volbu Ukládání do mezipaměti a ručně upravte soubor mezipaměti v adresáři
cache/mod_breadcrumbs.

## Progresivní ukládání do mezipaměti

Stejně jako konzervativní ukládání do mezipaměti ukládá progresivní ukládání do mezipaměti také výstup zobrazení komponent a modulů. Funkční rozdíl mezi nimi spočívá v tom, že při progresivním ukládání do mezipaměti **se u odhlášených uživatelů vždy ukládají do mezipaměti všechny moduly**. V tomto případě nemá nastavení *Bez ukládání do mezipaměti* u modulu žádný účinek. Pokud je možnost úložiště mezipaměti nastavena na *Soubor*, najdete soubor mezipaměti modulů (výstup všech modulů je uložen v jednom souboru) v adresáři `cache/com_modules`.

Progresivní ukládání do mezipaměti zapnete tak, že přejdete do Administrátor → Systém → Globální konfigurace → karta Systém a v části *Nastavení mezipaměti* nastavíte položku *Systémová mezipaměť* na *ZAPNUTO – progresivní ukládání do mezipaměti*.

Pokud jde o podmínky ukládání zobrazení komponent jádra Joomly do mezipaměti, **mezi konzervativním a progresivním ukládáním do mezipaměti není žádný rozdíl**.
Navzdory tomu, co se můžete dočíst na některých webových stránkách a v odpovědích na otázky na Stack Overflow, neplatí, že konzervativní ukládání do mezipaměti souvisí s dobou, kdy uživatel není přihlášen, a progresivní ukládání do mezipaměti s dobou, kdy je uživatel přihlášen.

## Shrnutí

Níže je uveden přehled typů ukládání do mezipaměti.

### Ukládání celé stránky do mezipaměti

- **Konfigurace**: Vestavěný plugin (Administrace → Rozšíření →
  Správce pluginů → Systém - Mezipaměť stránky)
- **Ukládá do mezipaměti**: každou celou stránku vašeho webu
- **Založeno na**: URL
- **Další informace**:
  - Volitelné ukládání do mezipaměti prohlížeče: Ukládá také do mezipaměti
    prohlížeče/počítače vašich návštěvníků
  - Ukládá do mezipaměti pouze stránky pro anonymní návštěvníky (nikoli
    pro přihlášené návštěvníky). Buďte opatrní při používání tohoto pluginu,
    pokud máte interaktivní web, kde chcete poskytovat obsah na základě
    informací ze session/cookie, nikoli pouze na základě samotné URL.
    Funkce jako nákupní košík nebudou fungovat.

### Ukládání zobrazení do mezipaměti

- **Konfigurace**: Globální nastavení -\> Mezipaměť
- **Ukládá do mezipaměti**: každé zobrazení komponenty
- **Založeno na**: URL, zobrazení, parametrech, ...
- **Další informace**: Vývojáři komponent musí tuto funkci zahrnout
  do svého kódu, aby fungovala. Většinou se tak neděje. Hlavní komponenta
  obsahu Joomla tuto funkci používá, ale pouze pro anonymní návštěvníky
  vašeho webu, přestože to není povinné pro každou komponentu.

### Ukládání modulů do mezipaměti

- **Konfigurace**: Globální nastavení -\> Mezipaměť
- **Ukládá do mezipaměti**: každý modul (samostatně konfigurovatelný
  prostřednictvím pokročilých parametrů každého modulu)
- **Založeno na**: ID modulu, úrovních zobrazení uživatele a parametru
  *Itemid* v požadavku HTTP
- **Další informace**: U některých modulů je nutné tuto funkci zakázat,
  aby se předešlo problémům

### Další možnosti ukládání do mezipaměti

Pokud si chcete prohlédnout další systémy a možnosti mezipaměti, můžete
se podívat na rozšíření třetích stran zaměřená na ukládání do mezipaměti.

### Moduly nebo úložiště mezipaměti

- **Konfigurace**: Globální nastavení -\> Mezipaměť

Zde můžete zvolit, který systém má váš web používat pro veškeré ukládání
do mezipaměti. Některé možnosti jsou: APC, Eaccelorator, File, Memcache,
Redis, XCache.

APC například ukládá do mezipaměti také operační kód PHP.

## Pro vývojáře

<div class="alert alert-warning">
Tato část vyžaduje revizi pro Joomla! 4/5.
</div>

Třída **JCache** umožňuje mnoho různých typů a úrovní ukládání do mezipaměti.
Následující podtřídy jsou určeny pro konkrétní účely, ale můžete přidat
vlastní nebo hlavní třídu používat mnoha různými způsoby.

Nezapomeňte, že první nalezená úroveň mezipaměti přepíše jakékoli hlubší
ukládání do mezipaměti. Předpokládám, že příliš mnoho úrovní je také
kontraproduktivní (*to je však třeba ověřit*).

- **JCacheView** ukládá do mezipaměti a vrací výstup daného zobrazení (v MVC).
  ID mezipaměti se automaticky generuje z URI, konkrétního zobrazení a jeho
  konkrétní metody, nebo můžete zadat vlastní.

To lze automaticky provést prostřednictvím funkce `display` základního
řadiče. Například v řadiči vaší komponenty:

    class DeliciousController extends JController {
        function display() {
            parent::display(true); //true asks for caching.
        }
    }

Je také třeba vzít v úvahu některé parametry URL. Podívejte se na tento
[Joomla StackExchange](http://joomla.stackexchange.com/questions/5781/how-can-i-use-joomlas-cache-with-my-components-view/7000#7000)

Mějte také na paměti, že žádné aktualizace (například počty zobrazení nebo
návštěv) NEBUDOU aktualizovány (pokud je nepřidáte mimo tuto metodu, a tedy
mimo jakoukoli hlubší část MVC).

- **JCachePage** ukládá do mezipaměti a vrací tělo stránky.
- **JCacheCallback** ukládá do mezipaměti a vrací výstup a výsledky
  funkcí nebo metod.

Pokud chcete ukládat dotazy do mezipaměti, je to vhodná třída, jak je
znázorněno zde: Using caching to speed up your
code

- **JCacheOutput** ukládá do mezipaměti a vrací výstup.

Je určena spíše pro ukládání konkrétní části kódu PHP do mezipaměti.
Funguje jako výstupní buffer, ale s ukládáním do mezipaměti.

*Přeložil openai.com*