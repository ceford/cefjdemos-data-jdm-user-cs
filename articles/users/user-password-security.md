<!--
{
    "source": "https://docs.joomla.org/J5.x:Enhancing_Password_Security_with_Symbolic_Characters",
    "title": "Zabezpe\u010den\u00ed u\u017eivatelsk\u00fdch hesel",
    "description": " ",
    "author": ""
}
-->

## Úvod

Ve formuláři *Uživatelé: Možnosti* na kartě *Možnosti hesla* jsou minimální hodnoty pro 
*Číslice*, *Symboly*, *Velká písmena* a *Malá písmena* ve výchozím nastavení všechny nastaveny na 0.
Pro lepší zabezpečení by měly být tyto hodnoty nastaveny na 1. Nová nebo změněná hesla 
pak musí obsahovat alespoň jeden znak z každé z těchto kategorií.

## Symboly

*Open Worldwide Application Security Project* (OWASP) doporučuje, aby byly při nastavování požadavků na hesla rozpoznávány a přijímány všechny 
speciální znaky dostupné na standardní americké klávesnici. 

```
 !"#$%&'()*+,-./:;<=>?@[\]^_`{|}~
 ```

Není to zřejmé, ale tento seznam zahrnuje také znak mezery.

[Speciální znaky hesel OWASP](https://owasp.org/www-community/password-special-characters)

Před verzí 5.2 bylo možné tyto symboly používat v heslech, ale některé z nich
nebyly pro účely ověřování hesel rozpoznávány jako symboly: 
```
@[]£^+±~<>/'",.
```

*Přeložil openai.com*