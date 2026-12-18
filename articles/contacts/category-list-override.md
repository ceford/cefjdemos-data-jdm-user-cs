<!--
{
    "source": "https://docs.joomla.org/category-list-override.md",
    "title": "P\u0159eps\u00e1n\u00ed seznamu kategori\u00ed",
    "description": "Nau\u010dte se vytvo\u0159it p\u0159eps\u00e1n\u00ed \u0161ablony pro vylep\u0161en\u00ed rozvr\u017een\u00ed seznamu kontakt\u016f v kategorii ",
    "author": ""
}
-->

## Seznam kontaktů v kategorii

Výchozí rozvržení kontaktů v kategorii je řízeno šablonou v kódu komponenty 
com_contacts. Výchozí rozvržení vypadá takto:

![kulturní výbor používající výchozí rozvržení a styl](../../../en/images/contacts/category-list-override/01-contacts-culture-committee.png)

Může to být jen můj osobní názor, ale výchozí rozvržení kontaktů mi nepřipadá 
zcela uspokojivé. Mé výhrady:

* Původní portrétní obrázky měly šířku 500 pixelů a byly příliš dominantní.
* Jméno kontaktu není dostatečně zvýrazněné.
* Odrážkový seznam osobních údajů nemá nadpis a působí izolovaně.
* Role dané osoby nemá nadpis.
* Pole s adresou a PSČ chybějí.
* Údaje o umístění jsou neúplné.
* Údaje jednotlivých kontaktů jsou uspořádány v tabulce a na úzkých obrazovkách jsou poněkud stěsnané.

Jak to tedy upravit podle mých představ? Řešením je vytvořit přepsání šablony 
a přidat vlastní styly. Zde je výsledek:

![obchodní výbor používající přepsání šablony a vlastní styly](../../../en/images/contacts/category-list-override/02-contacts-business-committee.png)

## Přepsání rozvržení šablony

Složka com_contact/tmpl/category obsahuje tři soubory PHP: default.php,
default_children.php a default_items.php. Poslední soubor v tomto seznamu obsahuje
tabulkové rozvržení seznamu.

Soubory přepsání se vytvářejí pomocí nabídky Systém / Šablony webu / Cassiopeia
Podrobnosti a soubory / Vytvořit přepsání. Vyberte com_contact a poté category.
Složka html pak obsahuje com_contact/category se třemi výše uvedenými soubory šablony. 

### Změňte soubor default.php na mydefault.php

Soubor `default.php` obsahuje řádek určující, které rozvržení se má použít pro 
každý jednotlivý záznam. Vyberte tento soubor k úpravám a **přejmenujte** jej na 
`mydefault.php` (nebo místo `my` použijte libovolný jiný prefix). V názvu souboru
nepoužívejte podtržítko!

Když později přejdete do formuláře Kontakty / Kategorie / Upravit, pole Rozvržení
na kartě Možnosti vám umožní vybrat mezi rozvržením komponenty a vaším přepsaným
rozvržením. Vypadá to takto:

```
---From Global Options---
  Use Global
---From Component---
  Default
---From cassiopeia Template---
  mydefault

```

### Upravte soubor mydefault.php

Řádek 20 souboru `mydefault.php` obsahuje `$this->subtemplatename = 'items';`.
Změňte `items` na `myitems`, takže řádky 18 až 23 budou vypadat takto:

```html
<div class="com-contact-category">
    <?php
        $this->subtemplatename = 'myitems';
        echo LayoutHelper::render('joomla.content.category_default', $this);
    ?>
</div>
```

### Změňte soubor default_items.php na mydefault_myitems.php

Soubor `default_items.php` obsahuje rozvržení pro každý kontakt. Je nutné jej
přejmenovat, aby zůstala zachována možnost použít původní rozvržení. První část
názvu není důležitá. Pro rozvržení se používá část `myitems`, na kterou se odkazuje
v souboru `mydefault.php`.

### Upravte soubor mydefault_myitems.php

Část `<table>...</table>` tohoto souboru se nachází na řádcích 85 až 204. Pro
přepsání rozvržení jsem označení tabulky nahradil následujícím označením mřížky Bootstrapu.
Na úzkých obrazovkách jsou tři sloupce uspořádány pod sebou. Na obrazovkách širších než
768 pixelů jsou sloupce vedle sebe. Upravené označení přesunulo
vlastní pole pod jméno kontaktu.

```
<div class="container-fluid text-center border border-2">
<?php $nrows = 0; foreach ($this->items as $i => $item) : ?>
    <?php if ($item->published !== 1 ||
        (!empty($item->publish_up) && strtotime($item->publish_up) > strtotime(Factory::getDate())) ||
        (!empty($item->publish_down) && strtotime($item->publish_down) < strtotime(Factory::getDate()))) { continue; } ?>
        <div class="row cat-list-row<?php echo $nrows % 2; $nrows += 1; ?> align-items-center">
            <div class="col-12 col-md-3">
                <?php if ($this->params->get('show_image_heading')) : ?>
                    <?php if ($item->image) : ?>
                        <?php echo LayoutHelper::render(
                            'joomla.html.image',
                            [
                                'src'   => $item->image,
                                'alt'   => 'official image of ' . $item->name,
                                'class' => 'contact-thumbnail img-thumbnail',
                            ]
                        ); ?>
                    <?php endif; ?>
                <?php endif; ?>
            </div>
            <div class="col-12 col-md-3">
                <div class="parliament-committee-fields">
                <a href="<?php echo Route::_(RouteHelper::getContactRoute($item->slug, $item->catid, $item->language)); ?>">
                    <span class="fs-2"><?php echo $this->escape($item->name); ?></span>
                </a>
                    <?php echo $item->event->beforeDisplayContent; ?>
                </div>
            </div>
            <div class="col-12 col-md-6 text-start">
                <?php if ($this->params->get('show_position_headings') && !empty($item->con_position)) : ?>
                    <strong><?php echo Text::_('COM_CONTACT_FIELD_INFORMATION_POSITION_LABEL'); ?></strong><br>
                    <?php echo $item->con_position; ?><br>
                <?php endif; ?>
                <?php if ($this->params->get('show_suburb_headings')) : ?>
                    <?php $location = []; ?>
                    <?php if (!empty($item->address)) : ?>
                        <?php $location[] = $item->address; ?>
                    <?php endif; ?>
                    <?php if (!empty($item->suburb)) : ?>
                        <?php $location[] = $item->suburb; ?>
                    <?php endif; ?>
                    <?php if (!empty($item->state)) : ?>
                        <?php $location[] = $item->state; ?>
                    <?php endif; ?>
                    <?php if (!empty($item->postcode)) : ?>
                        <?php $location[] = $item->postcode; ?>
                    <?php endif; ?>
                        <strong><?php echo Text::_('COM_CONTACT_FIELD_INFORMATION_ADDRESS_LABEL'); ?></strong><br>
                    <?php echo implode("<br>\n", $location); ?><br>
                <?php endif; ?>
                <?php if (!empty($item->misc)) : ?>
                    <?php echo $item->misc; ?>
                <?php endif; ?>
            </div>
        </div>
    <?php endforeach; ?>
</div>
```

## Stylování

Třídy stylů Bootstrapu lze definovat v souboru `mydefault_myitems.php`.
Například `<span class="fs-2">...</span>` se používá ke zvětšení velikosti písma jména kontaktu. Další styly lze přidat do souboru `user.css`, například
úpravu odrážkových seznamů, které se zobrazují pouze uvnitř značky
s třídou `contactList`.

Zde jsou styly zadané v souboru user.css, které slouží k dosažení rozvržení
obchodního výboru znázorněného výše.

```
.contact-thumbnail {
  max-width: 200px;
  margin-right: 1rem;
}
a:has(.contact-thumbnail) {
  font-weight: 700;
  font-size: larger;
}
#contactList ul {
  list-style-type: none;
  padding-left: 0;
}
.cat-list-row0 {
  background-color: #efefef;
}
.cat-list-row0:hover, .cat-list-row1:hover  {
  background-color: #ddd;
}
div.parliament-committee-fields {
  text-align: left;
  margin-top: 1rem;
}
div.parliament-committee-fields ul.fields-container {
  list-style-type: none;
  padding-left: 0;
}
div.parliament-committee-fields ul.fields-container span.field-label {
  font-weight: 700;
}
```

*Přeloženo službou openai.com*