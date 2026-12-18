<!--
{
    "source": "https://docs.joomla.org/jdocmanual?manual=user&heading=performance&filename=page-analysis.md",
    "title": "Anal\u00fdza str\u00e1nky",
    "description": " ",
    "author": ""
}
-->

## Lighthouse

> Lighthouse je open-source automatizovaný nástroj pro zlepšování kvality
webových stránek. Můžete jej spustit proti libovolné webové stránce, veřejné nebo
vyžadující ověření. Obsahuje audity výkonu, přístupnosti, progresivních webových
aplikací, SEO a dalších oblastí.

Je k dispozici jako doplněk pro Google Chrome a Firefox a lze jej
spustit z příkazového řádku. To je užitečné pro testování v místním vývojovém
prostředí.

Další informace najdete na webu Lighthouse pro Chrome pro vývojáře.

Nástroj můžete použít online na tomto webu PageSpeed Insights.

Následující snímek obrazovky ukazuje první část protokolu PageSpeed Insights:

![Protokol PageSpeed Insights](1148f68ef7fddb2a26750dc90acb99e)

## Zlepšení výkonu

Druhá část protokolu navrhuje způsoby, jak zlepšit výkon:

* **Odstranit zdroje blokující vykreslování** – potenciální úspora 540 ms.
Upřímně řečeno, je to příliš mnoho práce za příliš malou odměnu.
* **Povolit kompresi textu** Potenciální úspora 11 KiB. V části Globální
konfigurace, panel Server nastavte možnost Komprese stránek GZip na *Ano*. Zbývá
ještě minifikovat a komprimovat malé soubory JavaScriptu a CSS.
* **Omezit nepoužívané CSS** Potenciální úspora 62 KiB. Viníky jsou
template.min.css a joomla-fontawesome.min.css, ale to znamená upravit
CSS pro každou stránku webu, což je příliš náchylná k chybám práce za příliš
malou odměnu.
* **Doručovat statické prostředky s efektivní zásadou ukládání do mezipaměti** – nalezeno 21 prostředků.
Jsou uvedeny odkazy včetně odkazů specifických pro Joomla.

Celkové poselství je, že některé návrhy stojí za opravu a jiné
nikoli.

## Protokol pro mobilní zařízení vs. počítač

Protokol pro počítač se obvykle liší od protokolu pro mobilní zařízení. V tomto případě
byly zjištěny některé další problémy:

* **Správně nastavit velikost obrázků** – potenciální úspora 48 KiB. Značka obrázku je
ve skutečnosti optimalizována pomocí obrázků WebP o šířce 768 a 1200 pixelů. Zdá se, že
je vyžadována nějaká mezilehlá velikost.

## Přístupnost

* **Odkazy nemají rozpoznatelný název** Týká se to šipek doleva a doprava
v dolní části stránky, které slouží k navigaci vpřed nebo zpět. Text
byl vynechán, aby se předešlo problémům s překladem. Je třeba se nad tím znovu zamyslet!
* **Dotykové cíle nemají dostatečnou velikost nebo rozestupy** Týká se to
velikosti položek nabídky v levém a pravém sloupci. Potřebují více svislého
prostoru – je potřeba upravit CSS.

## Nejlepší postupy a SEO

Přestože oba získaly pro mobilní zařízení i počítač hodnocení 100, je třeba je znovu
zkontrolovat po každé změně návrhu.

## Shrnutí

Všechny problémy na tomto webu byly opraveny s výjimkou rozebrání souborů CSS a
minifikace malých souborů JavaScriptu a CSS.
*Přeloženo serverem openai.com*

