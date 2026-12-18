<!--
{
    "source": "https://docs.joomla.org/J4.x:Joomla_Standard_Font_Awesome_Fonts",
    "title": "P\u00edsma ikon Font Awesome",
    "description": " ",
    "author": ""
}
-->

## Ikony ve standardních šablonách

Standardní šablony Cassiopeia (web) a Atum (administrace) nabízejí sadu bezplatných ikon z Font Awesome.
Z historických důvodů máme pro přístup k ikonám dvě různé třídy CSS. Kromě toho se třída *prefixu* Font Awesome liší pro standardní ikony ***Joomla*** a ikony ***značek***.

## Jak ikony používat

### Standardní ikony Font Awesome

Ikony Font Awesome lze v HTML použít v kterékoli z následujících podob:

```html
    <i class="fa fa-!name!"></i>
    <i class="fa fa-!name! large-icon"></i>
    <i class="fa fa-!name!" style="font-size: 48px;"></i>

    <span class="fa fa-!name! large-icon"></span>
```

Prvek `<i>` s obsaženými třídami má přednost před prvkem `<span>`!

Nahraďte `!name!` jedním z názvů ikon ze seznamu **FA Icons - Joomla**. Pokud není zadána třída nebo styl velikosti písma, bude mít písmo ikony stejnou velikost jako jeho kontejner (odstavec, seznam, nadpis, ...)

Skutečná třída `fa-!name!` je doprovázena třídou prefixu. Třída prefixu `fa` je zkrácenou podobou `fas`, která je zkrácenou podobou `fa-solid`; místo ní lze použít také tuto třídu.

### Ikony značek Font Awesome

Ikony značek Font Awesome se od standardních ikon liší v první části názvu třídy, kde je `fab` namísto `fa`. 

```html
    <i style="font-size: 48px;" class="fab fa-!name!"></i>

    <span class="fab fa-!name! large-icon"></span>
```

Nahraďte `!name!` jedním z názvů ikon ze seznamu **FA Icons - Brands**.

Část prefixu je „fab“, což je zkrácená podoba „fa-brands“; místo ní lze použít také tuto třídu.

### Náhrady ikon IcoMoon pomocí Font Awesome

Ikony z J3! (IcoMoon) byly nahrazeny menší podmnožinou ikon Font Awesome. Lze je použít v následujících podobách:

```html
    <i style="font-size: 48px;" class="icon-!name!"></i>

    <span class="icon-!name! large-icon"></span>
```

Nahraďte `!name!` jedním z názvů ikon ze seznamu **FA Icons - IcoMoon**.

Část prefixu je `icon-` (příklady: `icon-calendar`, `icon-file`). Ikonu Joomla! zobrazí kterákoli z následujících podob:

```html
    <span class="icon-joomla large-icon"></span>

    <span class="icon-joomla" style="font-size:24px;"> </span>
```

## Velikost písma

Protože ikony jsou písma, můžete jejich velikost ovládat přidáním příkazu `class` nebo `style`. Třídu budete muset definovat v souboru stylů .css nebo .less.

## Zdroje CSS

V Joomla lze soubory CSS najít na následujících cestách:

Šablona Atum:

```
    media\templates\administrator\atum\css\vendor\fontawesome-free\fontawesome.css
```

Šablona Cassiopeia:

```
    media/system/css/joomla-fontawesome.css

    media/system/scss/joomla-fontawesome.scss 
```

## Dostupné ikony v Joomla!

Font Awesome Free 6.7.2

Prohlédněte si samostatné seznamy:

- Standardní ikony Font Awesome Joomla
- Ikony značek Font Awesome
- Náhradní ikony IcoMoon pro Font Awesome
*Přeložil openai.com*

