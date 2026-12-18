<!--
{
    "source": "https://docs.joomla.org/Localhost",
    "title": "Schema.org \u2013 Vlastn\u00ed",
    "description": " ",
    "author": ""
}
-->

## Účel

Plugin vlastního schématu slouží k zadávání vlastních informací ve formátu nezpracovaného JSON-LD. Nejedná se o typ Schema.org.

Otevřete formulář pro úpravu článku a výběrem karty Schema zvolte typ schématu a nastavte data pro tento typ. Pokud typ schématu není v seznamu, jeho plugin může být deaktivován. Hodnoty, které je třeba zadat do jednotlivých polí, jsou většinou zřejmé.

Toto je příklad ručně vytvořeného rozšířeného úryvku:

```json
{
  "@context": "https://schema.org",
  "@type": "WebPage",
  "name": "Your Article Title",
  "description": "A brief description of the article.",
  "timeRequired": "PT5M"
}
```

Vlastnost *timeRequired* představuje odhadovanou dobu čtení ve formátu trvání ISO 8601. V tomto případě PT5M znamená *5 minut*.

## Ukázkový snímek obrazovky

Níže je příklad pole vlastního schématu ve formuláři pro úpravu článku.

![Formulář pro úpravu vlastního schématu](../../../cs/images/schemas/custom/01-edit-schema-custom.png)

*Přeloženo webem openai.com*

