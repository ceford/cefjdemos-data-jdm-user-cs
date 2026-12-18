<!--
{
    "source": "https://docs.joomla.org/https:",
    "title": "Ponech\u00e1n\u00ed podnab\u00eddek otev\u0159en\u00fdch",
    "description": " ",
    "author": ""
}
-->

Modul nabídky lze použít k zobrazení vodorovné nabídky (obvykle v horní části stránky) nebo svislé nabídky (obvykle na levém či pravém postranním panelu). U vodorovné (horní) nabídky není žádoucí ponechávat podnabídku otevřenou. Proto je výchozím chováním modulu nabídky zavření podnabídek při načtení stránky.

## Chování přepínače stavu *open*

U svislé nabídky (v postranním panelu) je však často žádoucí ponechat podnabídku otevřenou, pokud obsahuje aktivní položku nabídky. V Joomla 6.0 byla zavedena nová třída CSS `nav-active-open`, která je určena ke kontrole toho, zda se podnabídky při načtení stránky automaticky otevřou pro aktivní položku nabídky. Nastavením této třídy toho nyní lze dosáhnout. Třída se nastavuje v modulu prostřednictvím administrace.

![nastavení třídy nabídky v administraci pro nav-active-open pro přepínač ponechání otevřené aktivní položky nabídky](../../../cs/images/menus/keep-submenus-open/01-menu-class-setting.png)

## Jak vytvořit nabídku postranního panelu bez přepínače rozbalení

Pokud chcete ponechat všechny podnabídky otevřené, přepínač rozbalení nepotřebujete. Místo toho použijte [přepsání šablony](jdocmanual?article=user/templates/template-overrides).

Takto se vytvoří toto konkrétní přepsání šablony:

1. Začněte výběrem položek Systém → Šablony → Šablony webu v nabídce administrátora a poté vyberte položku Podrobnosti a soubory Cassiopeia. Otevře se formulář Šablony: Přizpůsobit (Cassiopeia).

2. Přepněte na kartu Vytvořit přepsání a vyberte mod_menu:

![výběr přepsání šablony modulu nabídky](../../../cs/images/menus/keep-submenus-open/02-create-override-select-mod-menu.png)

Tím se zkopírují všechny soubory rozvržení nabídky z modulu nabídky do přepsání. Poté se vrátíte na kartu Editor.

3. Na kartě Editor rozbalte položky v části HTML → mod_menu. Zde najdete soubor `default.php`. Otevřete soubor a zkopírujte jeho obsah na bezpečné místo. Soubor zavřete.

4. Vytvořte nový soubor ve složce html → mod_menu. Jeho název nesmí obsahovat podtržítko. V tomto příkladu se nový soubor jmenuje `treedefault.php`. Díky tomu můžete v libovolném z modulů nabídky vybrat buď výchozí rozvržení nabídky, nebo toto alternativní rozvržení. V následujícím seznamu souborů přepsání je původní soubor označen červeně a nová alternativa zeleně.

![karta úprav přepsání mod_menu – otevření souboru default.php](../../../cs/images/menus/keep-submenus-open/03-edit-mod-menu.png)

4. Upravte nový soubor rozvržení. Následující kroky jsou uvedeny v opačném pořadí, aby se během úprav zachovala čísla řádků:

Změňte řádek 104 tak, aby obsahoval následující:

```
        echo '<ul class="list-unstyled ps-3" aria-hidden="false">';
```

Tím se nabídka ponechá otevřená a podnabídky se odsadí.

Nahraďte řádky 98–101 výrazem `break`

```php
                    echo '<button class="mod-menu__toggle-sub" aria-expanded="false">' .
                 break;
                    '<span class="icon-chevron-down" aria-hidden="true"></span>' .
                    '<span class="visually-hidden">' . Text::sprintf('MOD_MENU_TOGGLE_SUBMENU_LABEL', $item->title) . '</span>' .
                    '</button>';
```

Odstraňte řádky 93–94

```php
                    echo '<span class="icon-chevron-down" aria-hidden="true">' .
                        '</span></button>';
```

Odstraňte řádky 66–71

```php
    // The next item is deeper - add toggle only here it is a heading or separator
    if ($item->deeper && (int) $item->level === $startLevel && in_array($item->type, ['separator', 'heading'])) {
        // Add a toggle button.
        echo '<button class="mod-menu__toggle-sub" aria-expanded="false">';
    }
```

Odstraňte řádky 15–20

```php
/** @var Joomla\CMS\WebAsset\WebAssetManager $wa */
$wa = $app->getDocument()->getWebAssetManager();
$wa->getRegistry()->addExtensionRegistryFile('mod_menu');
$wa->usePreset('mod_menu.menu');
```

Toto je kompletní soubor přepsání `treedefault.php`:

```
<?php

/**
 * @package     Joomla.Site
 * @subpackage  mod_menu
 *
 * @copyright   (C) 2009 Open Source Matters, Inc. <https://www.joomla.org>
 * @license     GNU General Public License version 2 or later; see LICENSE.txt
 */

defined('_JEXEC') or die;

use Joomla\CMS\Helper\ModuleHelper;
use Joomla\CMS\Language\Text;

$tagId      = $params->get('tag_id', '') ?: 'mod-menu' . $module->id;
$id         = ' id="' . htmlspecialchars($tagId, ENT_QUOTES, 'UTF-8') . '"';
$startLevel = (int) $params->get('startLevel', 1);

// The menu class is deprecated. Use mod-menu instead
?>
<ul<?php echo $id; ?> class="mod-menu mod-list nav <?php echo $class_sfx; ?>">
<?php foreach ($list as $i => &$item) {
    $itemParams = $item->getParams();
    $class      = 'nav-item item-' . $item->id;

    if ($item->id == $default_id) {
        $class .= ' default';
    }

    if ($item->id == $active_id || ($item->type === 'alias' && $itemParams->get('aliasoptions') == $active_id)) {
        $class .= ' current';
    }

    if (in_array($item->id, $path)) {
        $class .= ' active';
    } elseif ($item->type === 'alias') {
        $aliasToId = $itemParams->get('aliasoptions');

        if (count($path) > 0 && $aliasToId == $path[count($path) - 1]) {
            $class .= ' active';
        } elseif (in_array($aliasToId, $path)) {
            $class .= ' alias-parent-active';
        }
    }

    if ($item->type === 'separator') {
        $class .= ' divider';
    }

    if ($item->deeper) {
        $class .= ' deeper';
    }

    if ($item->parent) {
        $class .= ' parent';
    }

    echo '<li class="' . $class . '">';

    switch ($item->type) :
        case 'separator':
        case 'component':
        case 'heading':
            require ModuleHelper::getLayoutPath('mod_menu', 'default_' . $item->type);
            break;
        default:
            require ModuleHelper::getLayoutPath('mod_menu', 'default_url');
            break;
    endswitch;

    // The next item is deeper.
    if ($item->deeper) {
        // Check type - add only on first level
        // @todo aria-label - set in menu item ???
        if ((int) $item->level === $startLevel) {
            switch ($item->type) {
                case 'heading':
                case 'separator':
                    break;

                default:
                    break;
            }
        }
        echo '<ul class="list-unstyled ps-3" aria-hidden="false">';
    } elseif ($item->shallower) {
        // The next item is shallower.
        echo '</li>';
        echo str_repeat('</ul></li>', $item->level_diff);
    } else {
        // The next item is on the same level.
        echo '</li>';
    }
}
?></ul>
```

## Výsledek

Výsledkem je jednoduchý seznam bez funkce přepínače pro modul nabídky v postranním panelu, jak je znázorněno vlevo:

![výsledek s přepsáním šablony – jednoduchý seznam bez tlačítek a funkcí přepínače](../../../cs/images/menus/keep-submenus-open/05-site-result.png)

*Přeloženo openai.com*

