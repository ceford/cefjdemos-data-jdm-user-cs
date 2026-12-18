<!--
{
    "source": "https://docs.joomla.org/J4.x:Read_More_Links",
    "title": "\u010cl\u00e1nek: Upravit \u2013 \u010c\u00edst v\u00edce",
    "description": " ",
    "author": ""
}
-->

## Rozvržení blogu a doporučených článků

Tato rozvržení obvykle zobrazují název článku a úryvek textu jako
upoutávku na celý článek. Uživatel může zobrazit celý článek buď
výběrem odkazu s názvem, nebo výběrem tlačítka Číst více. Každou z těchto
položek lze povolit nebo zakázat ve formuláři Články: Možnosti.

## Články: Možnosti

Nastavení příslušných možností článků:

- V nabídce administrace vyberte **Obsah → Články**.
- Na panelu nástrojů vyberte tlačítko **Možnosti**.
- Nastavte **Propojené názvy** na **Ano**, chcete-li používat názvy jako odkazy. Nebo nastavte **Ne** a spoléhejte se pouze na tlačítko Číst více.
- Nastavte **Odkaz „Číst více“** na **Zobrazit**, chcete-li používat tlačítko Číst více. Nebo nastavte **Skrýt**, chcete-li se spoléhat pouze na odkaz s názvem.
- Nastavte **Číst více s názvem** na **Zobrazit**. Nebo nastavte **Skrýt**, chcete-li zobrazit Číst více bez názvu.
- Nastavte **Omezení Číst více (znaky)** na vhodné číslo (výchozí hodnota je 100). Jde o počet znaků zobrazených v tlačítku Číst více za slovy `Číst více:`.
- Uložte nastavení a zkontrolujte výsledek v zobrazení webu.

Možná budete chtít s těmito nastaveními experimentovat a najít vhodnou
kombinaci.

## Články: Upravit

U jednotlivých článků můžete změnit text Číst více. Můžete jej například
zkrátit na `Číst dál:` nebo `Více:`:

- V nabídce administrace vyberte **Obsah → Články**.
- Vyberte článek, který chcete upravit.
- Vyberte kartu **Možnosti**.
- Přejděte dolů k poli **Text Číst více** a zadejte nový text.
- Uložte nastavení a zkontrolujte výsledek v zobrazení webu.

## Přepsání jazyka

Pokud chcete změnit výchozí text tlačítka Číst více,
postupujte následovně:

- Vyberte **Systém → Panel Správa → Přepsání jazyka**.
- V seznamu `Vybrat jazyk a klienta` vyberte
  **English (United Kingdom) - Site**.
- Vyberte tlačítko **Nový**.
- Ve formuláři Přepsání jazyků: Upravit zadejte **Read more** do pole
  Hledat text a hodnotu do pole Hledat.
- Vyberte **Hledat**
- Ach! Ukazuje se, že **Read more** se používá na mnoha různých
  místech s drobnými odlišnostmi.
- Vyberte položku s názvem JGLOBAL_READ_MORE_TITLE a hodnotou Read more: %s.
  Zkopíruje se do části Vytvořit nové přepsání formuláře.
- Změňte text, ale **nezapomeňte zachovat část %s**,
  protože jde o zástupný symbol názvu.
- Uložte změny a zkontrolujte zobrazení webu. Všechna tlačítka Číst více
  by měla obsahovat přepsaný text **kromě** článků, u kterých byl text
  nastaven přímo v článku.

Některá další místa, kde se používá Číst více, se nacházejí v modulech a
zdrojích zpráv. Možná budete chtít změnit některá z nich nebo všechna!

*Přeložil openai.com*