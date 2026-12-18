<!--
{
    "source": "https://docs.joomla.org/J4.x:Apache_PHP_Handler",
    "title": "Obslu\u017en\u00e9 rutiny PHP Apache",
    "description": " ",
    "author": ""
}
-->

## Poznámky

Chcete-li zjistit, kterou metodu váš webový server používá ke zpracování souborů PHP, použijte odkazy **Administrátor / Systém / Informace o systému** a vyberte kartu Informace o PHP. Na stránce vyhledejte **Server API**. Mezi běžné způsoby, kterými webový server Apache zpracovává soubory PHP, patří následující:

### DSO (mod_php)

- **Výhoda:** jedna z nejrychlejších dostupných obslužných rutin.
- **Nevýhoda:** funguje pouze s jednou verzí PHP; soubory uložené skripty PHP vlastní uživatel Apache **s výjimkou** použití ve spojení s mod_ruid2.
- **Rozpoznání:** Server API - Apache 2.0 Handler

### CGI/FastCGI

- **Výhoda:** skripty se spouštějí jako uživatel domény nebo subdomény, velmi rychlá obslužná rutina.
- **Nevýhoda:** pomalejší než mod_php, změny konfigurace PHP nelze umístit do souboru .htaccess.
- **Rozpoznání:** Server API - CGI/FastCGI

### FPM/FastCGI

- **Výhoda:** velmi rychlá, poskytuje další úroveň flexibility.
- **Nevýhoda:** používá více paměti než většina ostatních, změny konfigurace PHP nelze umístit do souboru .htaccess.
- **Rozpoznání:** Server API - FPM/FastCGI

### LSAPI (mod_lsapi)

LiteSpeed Server Application Programming Interface je obslužná rutina PHP navržená speciálně pro LiteSpeed Web Server s důrazem na vysoký výkon a efektivitu.

- **Výhody:**
   - Poskytuje podporu pro ukládání do mezipaměti.
   - Jedná se o nejvýkonnější obslužnou rutinu s nízkými nároky na paměť.
   - Není nutná žádná konfigurace.
   - Může pracovat s více verzemi PHP v rámci jednoho nastavení.
   - Podporuje direktivy konfigurace PHP prostřednictvím souborů .htaccess.
   - Je bezpečná, protože skripty se spouštějí jako vlastník domény.
- **Nevýhody:**
   - Nezpřístupňuje všechny možnosti LSAPI.
- **Rozpoznání:** Server API - ?

Na místním notebooku nebo stolním počítači můžete použít mod_php, ale možná budete muset nastavit uživatele Apache na své vlastní uživatelské jméno a nasměrovat kořen dokumentů na umístění ve vlastním prostoru souborů. Jinak budete mít problémy s oprávněními souborů a složek.

U hostingové služby musíte použít jednu z alternativ FastCGI nebo LSAPI. Hostingové služby vám mohou dát na výběr.

*Přeloženo openai.com*

