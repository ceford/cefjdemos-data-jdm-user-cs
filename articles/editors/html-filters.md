<!--
{
    "source": "https://docs.joomla.org/Entering_raw_HTML_in_editors",
    "title": "HTML filtry",
    "description": " ",
    "author": ""
}
-->

## Značka HTML textarea

V HTML se víceřádkové vstupní pole označuje jako textarea. Veškerý text mezi
otevírací a uzavírací značkou se zobrazí jako text, který může obsahovat značky
HTML. Příklad:
```
<textarea><p class="poem">The quick brown fox<br>
jumps over the lazy dog.</textarea>
```

Editory, jako jsou TinyMCE nebo CodeMirror, používají JavaScript k překrytí
prvku textarea jiným zobrazením, které umožňuje zadávání dat WYSIWYG nebo
zvýrazňování syntaxe. Tlačítko Přepnout pod polem editoru přepíná mezi
zobrazením textarea a zobrazením WYSIWYG.

Zobrazení editoru se používá pro obsah článků a některých modulů. Je však třeba
si uvědomit, že ne všechny značky HTML a atributy (například
class="xyz") jsou povoleny všem uživatelům. Některé nebo všechny mohou zmizet,
když obsah prvku textarea nebo editačního pole uložíte.

Je to způsobeno filtračními mechanismy, ať už v globální konfiguraci Joomla!,
nebo v konfiguraci editoru. Filtr editoru lze obejít výběrem možnosti *Žádný
editor* v nastavení *Uživatelského profilu*. Globální filtry obejít nelze, ale
můžete je změnit tak, aby vyhovovaly účelům vašeho webu.

## Výběr editoru uživatelem

V uživatelském profilu, který je dostupný přes nabídku Uživatelský účet /
Upravit profil v pravém horním rohu obrazovky administrace, můžete vybrat jeden
z dostupných editorů včetně možnosti Žádný. Formulář Upravit: Profil obsahuje
kartu Základní nastavení s polem pro výběr editoru. Obvykle je nastaven na
*– Použít výchozí –*, kterým je většinou TinyMCE. Můžete vybrat možnost
*Editor – žádný*. Tím obejdete filtrování značek HTML a atributů, které nejsou
povoleny v nastavení TinyMCE.

**Varování:** pokud vyberete *Editor – žádný* za účelem vytvoření obsahu
obsahujícího značky HTML zakázané filtrem editoru a poté se přepnete zpět na
výchozí editor, měli byste dbát na to, abyste tento obsah znovu neupravovali a
neukládali, jinak ztratíte všechny filtrované značky a atributy. Snadno se to
stane omylem a nezobrazí se žádné varování.

## Globální konfigurace: Textové filtry

Na domovské nástěnce vyberte Globální konfigurace a poté kartu Textové filtry.
Výchozí nastavení mají pro skupiny uživatelů Host, Veřejný a Registrovaný
vybranou možnost *Žádné HTML*. Každá z těchto skupin může mít příležitost
vyplnit textové pole, například ve formuláři kontaktu, který vyžaduje další
informace o problému, takže automatické odstranění všech značek HTML je obvykle
vhodné. Ostatní skupiny s výjimkou superuživatelů jsou omezeny výchozím
seznamem zakázaných prvků. Superuživatelé nemají žádné filtrování.

![globální konfigurace textových filtrů](../../../cs/images/editors/html-filters/01-global-configuration-filters-tab.png)

Poznámky vysvětlují, co je zahrnuto ve výchozím seznamu zakázaných prvků a jak
používat ostatní seznamy.

## Konfigurace TinyMCE pro textové filtry

Editory jsou v Joomla implementovány jako zásuvné moduly. Editor CodeMirror
nemá žádné nastavení textových filtrů. Chcete-li přizpůsobit editor TinyMCE,
vyhledejte jej a vyberte v seznamu zásuvných modulů. Přibližně v polovině
dlouhého seznamu nastavení najdete pole označené *Používat textový filtr
Joomla*, které je ve výchozím nastavení **Vypnuto**. Následující tři pole jsou
* **Zakázané prvky** – seznam značek, které budou vždy odstraněny. Výchozí seznam
  *script,applet,iframe* obsahuje značky, které představují bezpečnostní rizika.
* **Platné prvky** – pomocí tohoto seznamu omezíte platné značky na podmnožinu
  všech běžných značek HTML. Příklad: `a[href|target=_blank],strong/b,div[align],br`
* **Rozšířené platné prvky** – pomocí tohoto seznamu přidáte prvek k existující
  výchozí sadě pravidel nebo upravíte prvek ve výchozí sadě pravidel. Příklad:
  `img[class|src|border=0|alt|title|hspace|vspace|width|height|align|onmouseover|onmouseout|name]`

Další vysvětlení najdete v dokumentaci TinyMCE.

Chcete-li obejít textové filtry TinyMCE a používat textové filtry Joomla,
nastavte možnost *Používat textový filtr Joomla* na **Zapnuto**. Tři další výše
popsaná pole zmizí, protože se nepoužívají.

*Přeložil openai.com*