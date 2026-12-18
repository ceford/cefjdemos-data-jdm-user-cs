<!--
{
    "source": "https://docs.joomla.org/How_do_you_recover_or_reset_your_admin_password%3F",
    "title": "Obnoven\u00ed hesla administr\u00e1tora",
    "description": " ",
    "author": ""
}
-->

## Úvod

Za normálních okolností může superuživatel přidávat, upravovat a mazat uživatele a hesla ze seznamu uživatelů. V některých situacích to nemusí být možné. Například osoba, která znala heslo superuživatele, již není dostupná. Nebo superuživatel zapomněl použité heslo.

V takových případech jsou k dispozici dvě metody, které umožní administrátorovi webu přihlásit se jako superuživatel.

## Metoda 1: Úprava souboru configuration.php

Pokud máte přístup k souboru `configuration.php` instalace Joomly na svém serveru, můžete obnovit heslo superuživatele nebo vytvořit nového superuživatele, pokud se dokážete přihlásit jako manažer nebo administrátor.

Soubor `configuration.php` musíte otevřít v textovém editoru. Nejprve změňte jeho oprávnění na 644. Nástroje pro správu webu, jako jsou cPanel nebo Plesk (existují i jiné), vám to obvykle umožní provést online. Pokud ne, možná budete muset použít FTP, soubor stáhnout, změnit jej lokálně a znovu nahrát.

Přidejte tento řádek na konec souboru, ale před uzavírací složenou závorku:
```
    public $root_user='myname';
```

kde **myname** je uživatelské jméno s přístupem ke skupině *Manažer* nebo *Administrátor*, u kterého znáte heslo. Uživatelské jméno ze skupin *Autor*, *Editor* nebo *Vydavatel* nebude fungovat, protože tyto skupiny nemají přístup k administraci.

Tento uživatel bude nyní dočasným superuživatelem.

Přihlaste se do administrace a změňte heslo superuživatele, jehož heslo neznáte, nebo vytvořte nový účet superuživatele. Pokud vytvoříte nového uživatele, možná budete chtít starého uživatele podle okolností zablokovat nebo odstranit.

Po dokončení nezapomeňte použít odkaz *Klikněte zde a pokuste se to provést automaticky*, který se zobrazí v upozornění, a odstraňte tak řádek přidaný do souboru configuration.php. Pokud použití odkazu nebylo úspěšné, vraťte se zpět a přidaný řádek ze souboru configuration.php odstraňte pomocí textového editoru.

Pokud nemáte žádné uživatele, kteří znají svá hesla, možná budete muset provést změnu v databázi.

## Metoda 2: Úprava databáze

Pokud výše uvedené metody nefungovaly, máte ještě dvě další možnosti, které obě vyžadují přímou práci s databází MySQL.

### Změna hesla v databázi

Nejjednodušší možností je změnit heslo superuživatele v databázi na známou hodnotu. K tomu potřebujete přístup k databázi MySQL pomocí nástroje phpMyAdmin nebo jiného klienta. Tyto pokyny ukazují, jak změnit heslo na slovo **secret**.

Tato metoda bude fungovat pouze v případě, že vybraný uživatel patří do skupiny *Manažer* nebo *Administrátor*.

**Jakmile znovu získáte přístup, nezapomeňte změnit heslo superuživatele!**

1.  Otevřete phpMyAdmin a vyberte databázi webu Joomla!. Na levé straně obrazovky se zobrazí databázové tabulky.
2.  Najděte a vyberte tabulku *#__users*, kde *#_* je předpona tabulek vašeho webu.
3.  V zobrazení *Procházet* najděte uživatele, jehož heslo chcete změnit, a u tohoto řádku vyberte ikonu Upravit.
    - pokud je seznam dlouhý, vyberte nahoře tlačítko SQL a použijte tento dotaz:<br>
    `SELECT * FROM `xxxxx_users` WHERE `username` = 'username'`<br>
    kde místo `xxxxx` použijete předponu své databáze a místo `username` uživatelské jméno, které potřebujete najít.
4.  V editačním formuláři změňte heslo na<br>
    `d2064d358136996bd22421584a7cb33e:trd7TvKHx6dMeoMmBVxYmg0vuXEA4199`<br>
    a v dolní části formuláře vyberte tlačítko *Provést*. phpMyAdmin by měl zobrazit zprávu *Ovlivněné řádky: 1*. V tomto okamžiku by heslo mělo být **secret**.
5.  Přihlaste se pomocí tohoto uživatele a hesla a změňte heslo tohoto uživatele na bezpečnou hodnotu. Zkontrolujte všechny uživatele a ujistěte se, že jsou oprávnění. Pokud byl váš web napaden, možná budete chtít změnit všechna hesla na webu.

### Přidání nového superuživatele

Pokud změna hesla nefunguje nebo si nejste jisti, který uživatel je členem skupiny superuživatelů, můžete touto metodou vytvořit nového superuživatele.
1.  Otevřete phpMyAdmin a vyberte databázi webu Joomla!.
2.  Vyberte na panelu nástrojů tlačítko *SQL* a spusťte dotaz SQL nad vybranou databází. Zobrazí se pole s názvem „Spustit dotaz/dotazy SQL nad databází xxxxx“.
3.  Odstraňte z tohoto pole veškerý text a zkopírujte do něj následující dotaz. Nezapomeňte nahradit `xxxxx` vlastní předponou databáze.
    ```
    INSERT INTO `xxxxx_users`
       (`name`, `username`, `password`, `params`, `registerDate`, `lastvisitDate`, `lastResetTime`)
    VALUES ('Administrator2', 'admin2',
        'd2064d358136996bd22421584a7cb33e:trd7TvKHx6dMeoMmBVxYmg0vuXEA4199', '', NOW(), NOW(), NOW());
    INSERT INTO `xxxxx_user_usergroup_map` (`user_id`,`group_id`)
    VALUES (LAST_INSERT_ID(),'8');
    ```

    Vyberte tlačítko *Provést* a spusťte dotaz a přidejte nového superuživatele do tabulky.

V tomto okamžiku byste se měli být schopni přihlásit do administrace Joomly! pomocí uživatelského jména *admin2* a hesla *secret*.

Po přihlášení přejděte do seznamu uživatelů, změňte heslo na novou bezpečnou hodnotu a k účtu přidejte platnou e-mailovou adresu.

Pokud existuje možnost, že byl váš web *napaden*, nezapomeňte zkontrolovat, zda jsou všichni uživatelé oprávnění, zejména členové skupiny superuživatelů.

## Alternativní dočasná hesla

**Varování:** Hodnoty hesel uvedené na této stránce jsou veřejně známé a
slouží pouze k obnovení přístupu. Abyste se vyhnuli napadení, nezapomeňte po
přihlášení změnit dočasné heslo na bezpečnou hodnotu.

    password = "this is the MD5 and salted hashed password"
    ------------------------------------------------------
    admin  = 433903e0a9d6a712e00251e44d29bf87:UJ0b9J5fufL3FKfCc0TLsYJBh2PFULvT
    secret = d2064d358136996bd22421584a7cb33e:trd7TvKHx6dMeoMmBVxYmg0vuXEA4199
    OU812  = 5e3128b27a2c1f8eb53689f511c4ca9e:J584KAEv9d8VKwRGhb8ve7GdKoG7isMm

*Přeložil openai.com*