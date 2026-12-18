<!--
{
    "source": "https://docs.joomla.org/J3.x:Adding_custom_fields",
    "title": "P\u0159\u00edklad p\u0159eps\u00e1n\u00ed \u0161ablony",
    "description": " ",
    "author": ""
}
-->

## Automatické zobrazení polí

Každé z dostupných polí má možnost označenou *Automatické zobrazení*,
kterou lze nastavit na jednu z následujících hodnot:

* Po titulku
* Před obsahem zobrazení
* Po obsahu zobrazení
* Nezobrazovat automaticky

Pokud je vybrána poslední z těchto možností, pole se nezobrazí, dokud
nevytvoříte přepsání šablony, které jeho zobrazení zajistí. Případně můžete
do článku přidat `{field ID}` a umístit tak pole kamkoli chcete. Musíte však
pamatovat na to, že to budete muset udělat v každém článku.

Tento příklad ukazuje, jak vytvořit přepsání šablony pro kontakt. Tyto
postupy lze použít také pro komponenty Obsah a Uživatel.

## Vytvoření přepsání šablony

V nabídce administrace:

* Vyberte **Systém / Šablony webu / Cassiopeia – podrobnosti a soubory**
* Vyberte kartu **Vytvořit přepsání**.
* V panelu *Komponenty* vyberte **com_contact**
* Ze seznamu dostupných zobrazení vyberte **Kontakt**. Jedná se o rozvržení
  jednoho kontaktu.

V panelu **Editor**:
* Vyberte **html / com_contact / contact / default.php**, což je soubor,
  který určuje celkové rozvržení stránky jednoho kontaktu.
* Posuňte se v tomto souboru dolů a všimněte si řady bloků `<php if (...) : ?>`.
  Každý z nich zobrazí nebo skryje část textu v závislosti na nastavení
  kontaktu.
* Všimněte si řádků obsahujících
```
    <?php echo $this->item->event->afterDisplayTitle; ?> (line 73)
    <?php echo $this->item->event->beforeDisplayContent; ?> (line 98)
    <?php echo $this->item->event->afterDisplayContent; ?> (line 189)
```

Jedna z těchto proměnných nebo žádná z nich je naplněna v závislosti na hodnotě
pole Automatické zobrazení.

## Použití polí v přepsání

Všechna pole odpovídající aktuální položce jsou dostupná prostřednictvím
vlastnosti `$this->item->jcfields`, což je pole obsahující následující údaje
pro každé pole (tento příklad se týká pole Editor):

```php
    Array
    (
        [4] => stdClass Object
            (
                [id] => 4
                [title] => article-editor
                [name] => article-editor
                [checked_out] => 0
                [checked_out_time] => 0000-00-00 00:00:00
                [note] =>
                [state] => 1
                [access] => 1
                [created_time] => 2017-04-07 12:08:59
                [created_user_id] => 856
                [ordering] => 0
                [language] => *
                [fieldparams] => Joomla\Registry\Registry Object
                    (
                        [data:protected] => stdClass Object
                            (
                                [buttons] =>
                                [width] =>
                                [height] =>
                                [filter] =>
                            )

                        [initialized:protected] => 1
                        [separator] => .
                    )

                [params] => Joomla\Registry\Registry Object
                    (
                        [data:protected] => stdClass Object
                            (
                                [hint] =>
                                [render_class] =>
                                [class] =>
                                [showlabel] => 1
                                [disabled] => 0
                                [readonly] => 0
                                [show_on] =>
                                [display] => 2
                            )

                        [initialized:protected] => 1
                        [separator] => .
                    )

                [type] => editor
                [default_value] =>
                [context] => com_content.article
                [group_id] => 0
                [label] => article-editor
                [description] =>
                [required] => 0
                [language_title] =>
                [language_image] =>
                [editor] =>
                [access_level] => Public
                [author_name] => Super User
                [group_title] =>
                [group_access] =>
                [group_state] =>
                [value] => Bar
                [rawvalue] => Bar
            )
    )
```

## Vykreslení pole

K vykreslení každého pole se používá funkce `FieldsHelper::render()`. Nejprve
přidejte příkaz
`use Joomla\Component\Fields\Administrator\Helper\FieldsHelper;` do seznamu
příkazů `use` na začátku souboru přepsání:

```php
defined('_JEXEC') or die;

use Joomla\CMS\Helper\ContentHelper;
use Joomla\CMS\HTML\HTMLHelper;
use Joomla\CMS\Language\Text;
use Joomla\CMS\Layout\FileLayout;
use Joomla\CMS\Layout\LayoutHelper;
use Joomla\CMS\Plugin\PluginHelper;
use Joomla\CMS\Router\Route;
use Joomla\Component\Contact\Site\Helper\RouteHelper;
use Joomla\Component\Fields\Administrator\Helper\FieldsHelper;
```

Poté použijte kód níže kdekoli, kam chcete ve své šabloně umístit pole:
```php
<?php foreach ($this->item->jcfields as $field) : ?>
    <?php echo FieldsHelper::render($field->context, 'field.render', array('field' => $field)); ?><br>
<?php endforeach ?>
```

Nebo pro nezpracované přepsání, které nepřekládá popisek:

```php
<?php foreach ($this->item->jcfields as $field) : ?>
    <?php echo $field->label . ':' . $field->value; ?><br>
<?php endforeach ?>
```

## Načítání jednotlivých polí

Chcete-li do obsahu přidat jednotlivá pole, začněte výběrem konkrétních názvů
pro vlastní pole pomocí pole **Název**, které bude použito k přímému odkazování
na vaše pole v kódu přepsání. Na kartě `Možnosti` vyberte v poli
`Automatické zobrazení` možnost **Ne**, aby se pole automaticky nezobrazovalo
na žádné ze standardních pozic.

Chcete-li poté v přepsání povolit přímý přístup k vlastním polím podle názvu,
umístěte na začátek souboru níže uvedený kód. Tento postup byste měli použít
v každém souboru přepsání PHP, do kterého chcete umístit jednotlivá vlastní
pole.

```php
<?php foreach($this->item->jcfields as $jcfield) {
    $this->item->jcFields[$jcfield->name] = $jcfield;
} ?>
```

Nakonec byste měli na místo, kde chcete zobrazit popisek nebo hodnotu pole,
přidat kód pro umístění pole.

Chcete-li do přepsání přidat **popisek** pole, vložte níže uvedený kód
a nahraďte `name-of-field` názvem pole.

```php
<?php echo $this->item->jcFields['name-of-field']->label; ?>:&nbsp;
```

Chcete-li do přepsání přidat **hodnotu** pole, vložte níže uvedený kód
a nahraďte `name-of-field` názvem pole.

```php
<?php echo $this->item->jcFields['name-of-field']->rawvalue; ?>
```

Tento kód můžete přidat do libovolné části přepsání. Příklady: obsah prvku
div, atribut src ve značce `img`, uvnitř atributu třídy CSS
apod.

*Přeložil openai.com*