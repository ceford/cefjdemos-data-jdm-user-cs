<!--
{
    "source": "https://docs.joomla.org/Multiple_Domains_and_Web_Sites_in_a_single_Joomla!_installation",
    "title": "V\u00edce dom\u00e9n a webov\u00fdch str\u00e1nek v jedin\u00e9 instalaci Joomla!",
    "description": " ",
    "author": ""
}
-->

**Poznámka:** Tento článek byl naposledy aktualizován v roce 2012!

Ačkoli je osvědčeným postupem poskytnout každému webu vlastní doménu,
instalaci Joomla! a databázi, mohou nastat zvláštní okolnosti, za
kterých je řešení s více weby v rámci jediné instalace Joomla!
opodstatněné.

## Ukázková aplikace

Malá firma „Johnson Candies“ má dvě samostatné, ale související
značky: *Red Candy* a *Yellow Candy*. Potřebuje jediný web založený na
Joomla!, na kterém budou viditelné oba druhy cukrovinek, přičemž každý
z nich bude mít na webu Joomla! vlastní domovskou stránku odpovídající
doménám `www.redjohnsoncandy.com` a `www.yellowjohnsoncandy.com`.

Každá značka a web navíc **vyžaduje vlastní vzhled**: pro jednu žlutou
šablonu a pro druhou červenou šablonu.

## Výhody

Zahrnutím obou značek do jediné webové instalace Joomla! může společnost
Johnson Candies ušetřit čas při úpravách (stačí jediné přihlášení),
sdílet články a data mezi oběma značkami (nebo weby) a používat jedinou
funkci, například formulář Kontaktujte nás, pro obě značky.

## Postup implementace

### Příprava domén

Pro svůj hostingový účet používejte jako obvykle jednu doménu. V
ovládacím panelu hostingového účtu vytvořte požadované doplňkové domény.
Pro účely tohoto návodu použijeme kromě základního názvu domény
`www.yellowjohnsoncandy.com` také `www.redjohnsoncandy.com`.

### Instalace a nastavení Joomla!

Nainstalujte a nastavte Joomla! obvyklým způsobem. Poté vytvořte články,
nabídky a moduly pro jednotlivé weby.

### Vytvoření šablon

Dále vytvořte a nainstalujte potřebné šablony – jednu pro každý web,
který chcete mít. Ve výše uvedeném příkladu byste vytvořili šablonu pro
*červené cukrovinky* s názvem *Červená šablona* a šablonu pro *žluté
cukrovinky* s názvem *Žlutá šablona*. Po instalaci šablon je přiřaďte k
příslušným položkám nabídky pomocí správce šablon Joomla! v
administrátorské části Joomla!.

### Přidání přesměrování

#### Možnost č. 1: Vytvoření přesměrování pomocí souboru .htaccess (Apache)

**Poznámka:** *Nejprve v Joomla! povolte SEF adresy URL*

Jednou z možností je použít soubor .htaccess (Apache) k přesměrování
požadavků na danou doménu na konkrétní stránku Joomla!.

Naším cílem je přesměrovat všechny požadavky na doménu Red Candy na
určitou stránku webu Joomla!. V tomto příkladu přesměrujeme všechny
požadavky na `www.redjohnsoncandy.com` na stránku kategorie ve formátu
blogu. Této položce nabídky byste předem přiřadili šablonu „červené
cukrovinky“, abyste vytvořili dojem samostatného webu.
```
#The following rule works, but it changes which domain name displays.
RewriteCond %{HTTP_HOST} ^(www\.)?redjohnsoncandy\.com$
RewriteRule (.*) http://www.yellowjohnsoncandy.com/index.php?option=com_content&view=category&layout=blog&id=3&Itemid=12 [R=301,L]
```

Funguje to – nevýhody si však můžete okamžitě všimnout. Ačkoli uživatel
úspěšně prohlíží web Red Candy, stále uvidí název domény Yellow Candy.
Bohužel, pokud používáte současně .htaccess a parkování domény
(technicky přesměrování), je to nutné, abyste zabránili vytvoření
CYKLUSU.

#### Možnost č. 2: Vytvoření přesměrování pomocí hlavičky PHP

Výhodou tohoto řešení je zachování dojmu samostatných domén/webů pro
návštěvníka. Namísto použití .htaccess (Apache) pro přesměrování
použijeme jednu ze šablon webu.

V tomto příkladu je základní doménou `www.redjohnsoncandy.com`. Pro tuto
oblast jste vytvořili šablonu s názvem *Červená šablona*. Trik spočívá
v otevření souboru index.php šablony „Červená šablona“ a přidání
následujícího kódu **jako úplně prvních řádků** primárního souboru
index.php instalace.

```php
<?php
$domain = $_SERVER["HTTP_HOST"];
$uri = $_SERVER["REQUEST_URI"];
$url = $domain . $uri;

if (($url == "redjohnsoncandy.com/") ||
   ($url == "www.redjohnsoncandy.com/")) {
   header("Status: 301 Moved Permanently");
   header("Location: http://www.redjohnsoncandy.com/index.php?option=com_content&view=category&layout=blog&id=3&Itemid=12");
}
?>
```

Výhoda je následující: Návštěvník bude nyní přesměrován na příslušnou
stránku *červeného webu*, ke které je přiřazena *Červená šablona*,
**pouze** v případě, že přišel z domény „červeného webu“. Jinak je
podmíněné pravidlo PHP ignorováno a načte se žlutý web.

Je důležité pamatovat také na vyžádání URI (URL, která následuje za
samotnou doménou), abyste mohli provádět přesměrování v rámci stejné
domény. Pokud URI není v URL viditelné, proměnná obsahuje znak „/“. Proto
je nutné porovnávat samotnou URL se znakem „/“ na konci. Tímto způsobem
budete moci provádět přesměrování 301 v rámci stejné domény. V opačném
případě vytvoříte v procesu přesměrování nekonečnou smyčku.

#### Možnost č. 3: Vytvoření přesměrování pomocí hlavičky PHP pro více domén s konkrétními přesměrováními domén na vlastní šablony

Řešení pro jeden webový prostor s různými doménami a jedinou instalací
Joomla!, které v závislosti na doméně, ze které uživatel na web přišel,
přesměruje na jinou výchozí stránku. Vložte následující kód PHP
**jako úplně první část** primárního souboru index.php instalace. Chcete-li
přiřadit další doménu, jednoduše zkopírujte funkci „if“ a upravte ji
stejným způsobem pomocí hodnot druhé domény. Chcete-li dále nastavit
zobrazení šablon, budete muset přiřadit různé aliasy položek modulů nebo
odkazů a nastavit zobrazení šablon ve správci šablon Joomla!. Nastavení
aliasu je nutné při použití nastavení SEF.
```php
<?php
$domain = $_SERVER["SERVER_NAME"];
$requri = $_SERVER['REQUEST_URI'];
if (($domain == "www.example.de" && $requri == "/" ||
   $domain == "example.de"))  {
   header("Status: 301 Moved Permanently");
   header("Location: http://www.example.de/index.php?option=com_content&view=article&id=6");
}
?>
```

*Přeložil openai.com*