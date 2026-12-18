<!--
{
    "source": "https://docs.joomla.org/J4.x:Template_Overrides",
    "title": "P\u0159eps\u00e1n\u00ed \u0161ablon",
    "description": " ",
    "author": ""
}
-->

## Úvod

Rozšíření Joomla definují vzhled svého výstupu pomocí souborů šablon,
které obsahují HTML a HTML značky generované pomocí PHP, a souborů CSS,
které definují rozložení, barevné schéma, písma a podobně. To může
dokonale vyhovovat vašim potřebám, zejména proto, že vzhled můžete
upravit vlastními styly CSS. Někdy však chcete zobrazit další
informace nebo naopak méně informací. V takovém případě je třeba
vytvořit přepsání šablony.

Mnohá rozšíření Joomla mají poměrně složité výstupní šablony, které se
obtížně čtou. Pro práci s některými z nich potřebujete dobré znalosti
HTML, PHP a CSS. Tento článek proto znázorňuje postup vytvořením
přepsání odhlašovacího formuláře, který je ve skutečnosti součástí
přihlašovacího modulu mod_login. Vlastník webu by chtěl, aby
odhlašovací formulář zobrazoval čas, kdy dojde k automatickému
odhlášení po určité době nečinnosti.

## Příklad: Přepsání šablony pro mod_login

Začněte výběrem položek **Systém → Šablony → Šablony webu** v nabídce
administrace a poté vyberte položku Podrobnosti a soubory Cassiopeia.
Otevře se formulář Šablony: Přizpůsobit (Cassiopeia):

![přizpůsobení šablony Cassiopeia – karta webu](../../../en/images/templates/template-overrides/01-templates-customise-cassiopeia.png)

**Důležité:** neupravujte žádný ze souborů dodávaných jako součást
šablony Cassiopeia. Při další aktualizaci Joomla mohou být tyto soubory
přepsány a vaše úpravy budou ztraceny.

Složka html je místem, kde se nacházejí přepsání. Pokud složku html
rozbalíte, uvidíte, že již obsahuje přepsání pro rozvržení,
mod_custom, mod_menu a tinymce. Rozbalte jednotlivé položky a podívejte
se, co obsahují. V této fázi zde mod_login není.

## Vytvoření přepsání

Výběrem karty Vytvořit přepsání zobrazíte seznam modulů, komponent,
zásuvných modulů a rozvržení, pro které můžete vytvořit přepsání:

![přizpůsobení šablony Cassiopeia – karta přepsání](../../../en/images/templates/template-overrides/02-cassiopeia-customisation-create-overrides.png)

Vyberte položku mod_login. Soubory PHP šablony mod_login se zkopírují
do složky html a budete vráceni na kartu Editor. Rozbalte složky html
a mod_login. Uvidíte soubory default.php a default_logout.php.

Soubor default.php nepotřebujete, protože jde o přepsání přihlašovacího
formuláře. Vyberte jej a poté na panelu nástrojů klikněte na tlačítko
**Odstranit soubor**. V dialogovém okně s upozorněním potvrďte, že
chcete soubor odstranit.

Všimněte si, jak snadno lze soubory odstranit, pokud si to rozmyslíte.
Pomocí tlačítka Spravovat složky můžete odstranit také celé složky.
Dávejte pozor, abyste neodstranili něco, co jste sami nevytvořili.

## Úprava souboru default_logout.php

Na kartě Editor vyberte soubor default_logout.php. Všimněte si tlačítek
vpravo nahoře: Zobrazit původní soubor a Zobrazit rozdíly. Druhá volba
byla pro následující snímek obrazovky nastavena na Ano, aby zobrazila
několik řádků kódu přidaných poblíž začátku souboru. Tyto řádky kódu
vypočítávají, kdy po načtení stránky obsahující odhlašovací formulář
vyprší uživatelská relace.

![přizpůsobení šablony Cassiopeia – karta přepsání](../../../en/images/templates/template-overrides/03-cassiopeia-customisation-edit-logout-override.png)

Oblast Rozdíly zobrazuje přidané řádky se zeleným pozadím a odstraněné
řádky s červeným pozadím. V tomto případě nebyly odstraněny žádné řádky.
Kód je uveden zde, pokud jej chcete zkopírovat a sami vyzkoušet.

```php
    use Joomla\CMS\Factory;

    date_default_timezone_set('Europe/London');
    $config = Factory::getContainer()->get('config');
    $lifetime = $config->get('lifetime', 0);
    $time = time() + $lifetime * 60;
    $endTime = date('H:i:s', $time); // time() returns a time in seconds already
```

Dále v souboru přepsání, na řádku 36, bylo přidáno několik dalších řádků,
které zobrazí požadovanou zprávu:

```html
<p class="text-center">
Your session will expire at <br><?php echo $endTime; ?>
</p>
```

Uložte stránku a znovu načtěte stránku webu obsahující odhlašovací
formulář.

![přizpůsobení šablony Cassiopeia – karta přepsání](../../../en/images/templates/template-overrides/04-cassiopeia-customisation-logout-override-result.png)

Při každém opětovném načtení stránky byste měli vidět změnu
odhlašovacího formuláře. Co když si to ale rozmyslíte? Nebo chcete mít
jiné možnosti pro různé skupiny uživatelů? Seznamte se s rozvrženími,
která jsou tématem samostatného článku.

## Jiná přepsání

Karta Vytvořit přepsání ve formuláři Šablony: Přizpůsobit (Cassiopeia)
slouží k vytvoření přepsání libovolných prvků výstupu Joomla, pro které
je možné přepsání vytvořit. Názvy složek přepsání většinou začínají
řetězci com\_, mod\_ nebo plg\_. Všimněte si, že druhá část názvu složky
přepsání zásuvného modulu označuje skupinu zásuvného modulu. Zde je
příklad výběru složek přepsání:

![přizpůsobení šablony Cassiopeia – karta přepsání](../../../en/images/templates/template-overrides/05-templates-customise-example-override-folder.png)

## Přepsání rozvržení

Malé soubory rozvržení se často používají pro jednotlivé prvky stránek
Joomla!. Tlačítko Číst více u článku, úvodní obrázek a celý obrázek
jsou příklady prvků, které jsou generovány vlastními soubory rozvržení.
Tato mikro-rozvržení se nacházejí ve složce /layouts. Například v
zobrazení Kategorie – blog obsahuje soubor blog_item.php kód pro
umístění názvu článku, úvodního obrázku, úvodního textu a také různých
dalších relevantních částí stránky. Dosahuje toho pomocí volání
LayoutHelper, kterému předává rozvržení, jež se má použít, jako parametr.
Toto je příklad volání pro vložení názvu článku do rozvržení blogu:

```php
<?php echo LayoutHelper::render('joomla.content.blog_style_default_item_title', $this->item); ?>
```

Umístění souboru pro tento konkrétní prvek zjistíte nahrazením teček
lomítky, přidáním /layouts/ na začátek a .php na konec:

```php
    JOOMLAROOT/layouts/joomla/content/blog_style_default_item_title.php
```

Po vytvoření souboru s přepsáním se nachází zde:

```php
    JOOMLAROOT/templates/cassiopeia/html/layouts/joomla/content/blog_style_default_item_title.php
```

## Další informace

- Základy šablon
- Složky a soubory šablony Cassiopeia
- Přizpůsobení šablony Cassiopeia
- Přepsání šablon
- Rozvržení šablon
- Zjednodušená šablona Cassiopeia – případová studie – jednoduchá šablona založená 
  na šabloně Cassiopeia

*Přeloženo openai.com*