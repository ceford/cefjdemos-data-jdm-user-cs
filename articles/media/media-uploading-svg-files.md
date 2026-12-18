<!--
{
    "source": "https://docs.joomla.org/J4.x:Media:_Uploading_SVG_files",
    "title": "Nahr\u00e1v\u00e1n\u00ed soubor\u016f SVG",
    "description": " ",
    "author": ""
}
-->

## Úvod

Soubory SVG (Scalable Vector Graphics) nejsou v Joomle ve výchozím nastavení
podporovány. Aby je komponenta Média podporovala, je nutné provést několik
kroků.

## Možnosti médií

V nabídce administrátora:

* Vyberte **Média** z *domovské nástěnky* nebo z nabídky *Obsah*.
* Na panelu nástrojů Média vyberte tlačítko **Možnosti**.

Je třeba aktualizovat 3 pole, všechna obsahují seznamy hodnot oddělených čárkami,
takže stačí na konec přidat čárku a příslušnou hodnotu:

- Do pole *Povolené přípony* přidejte na konec již dostupného
  seznamu: `,svg`.
- Do pole *Povolené přípony obrázků* přidejte na konec již dostupného
  seznamu: `,svg`.
- Do pole *Povolené typy MIME* přidejte na konec již dostupného seznamu:
  `,image/svg+xml`.
- **Uložit a zavřít**

Od této chvíle byste měli být schopni nahrávat soubory SVG do Správce médií.
Pokud ovšem...

## Joomla stále brání nahrávání souborů SVG?

SVG není rastrový formát obrázků (jako soubory PNG, které obsahují pixely),
je zapsán v XML (Extensible Markup Language). Je založený na textu,
lze jej přímo použít v DOM (Document Object Model), CSS může měnit
vlastnosti a JavaScript může přidávat interaktivitu.

Soubory SVG jsou proto náchylné ke všem typům útoků souvisejících s XML:

- Cross-site scripting – neboli XSS (prostřednictvím značky `<script>` a událostí).
- Injekce HTML (prostřednictvím prvku `<foreignObject>` – foreignObject umožňuje
  zahrnout prvky z jiného oboru názvů XML).
- Odepření služby (pokud je prvek `<xlink:href>` zneužit).

Od verze Joomla 4.1 se k ověřování obsahu každého
souboru SVG nahraného prostřednictvím Správce médií používá nástroj pro
sanitizaci. Pravidla jsou přísná a zajišťují, že soubory nemohou poškodit web.
Některé soubory proto může být nutné před úspěšným nahráním **ručně vyčistit**
(pamatujte, že soubory SVG jsou textové soubory a lze je upravovat v textovém
editoru) nebo pomocí externího nástroje.

**Tip:** tyto stránky vyčistí soubory SVG vytvořené v aplikaci *Inkscape*:

* [Test sanitizace SVG](https://svg.enshrined.co.uk/)
* [Čištění a optimalizace SVG](https://iconly.io/tools/svg-cleaner)
* [SVGminify.com](https://www.svgminify.com/)

*Přeložil openai.com*