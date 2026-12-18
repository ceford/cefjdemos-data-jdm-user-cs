<!--
{
    "source": "https://docs.joomla.org/Verifying_permissions",
    "title": "Opr\u00e1vn\u011bn\u00ed soubor\u016f: Linux",
    "description": " ",
    "author": ""
}
-->

## Úvod

Následující informace se týkají serverů založených na Linuxu. Pokud je váš webový
server založen na Microsoft Windows (IIS), přečtěte si
[Oprávnění: Windows](jdocmanual?article=user/test-installations/permissions-windows).

V závislosti na konfiguraci zabezpečení vašeho webového serveru jsou doporučená 
výchozí oprávnění:

- 755 pro adresáře
- 644 pro soubory
- 444 pro soubor `configuration.php` (když je uložena změna globální konfigurace,
  Joomla nejprve změní oprávnění na 644, uloží změnu a poté změní oprávnění zpět na 444)

<div class="alert alert-warning">
Varování!

Nikdy nepoužívejte 777, pokud nevíte, co děláte! Nepoužívejte rozšíření, která 
vyžadují oprávnění 777!
</div>

## Jak zjistit oprávnění

K zobrazení a změně oprávnění souborů nebo složek webu je k dispozici celá řada
metod. Prohlížeč souborů v ovládacím panelu hostingu nebo běžný program
[File Transfer Protocol (FTP)](https://en.wikipedia.org/wiki/File_Transfer_Protocol)
by měl poskytovat možnost zobrazit a změnit oprávnění souborů a složek.
Příkazový řádek je vhodný pro ty, kteří mají přístup k terminálu a znají
systémové příkazy.

V závislosti na tom, co používáte, byste měli vidět něco podobného jako na tomto obrázku
části kořenového systému souborů Joomla v cPanelu:

![ověření oprávnění v cPanelu](../../../en/images/test-installations/permissions-linux/01-verifying-permissions-cpanel.png)

Oprávnění jsou zcela vpravo a předchází jim nula, která označuje, že
jde o osmičková čísla. Měl by existovat formulář pro změnu oprávnění
jedné nebo více vybraných položek:

![změna oprávnění v cPanelu](../../../en/images/test-installations/permissions-linux/02-verifying-permissions-cpanel-change.png)

V okně terminálu se oprávnění souborů a složek zobrazují jako skupiny písmen
místo čísel (počáteční `d` označuje, že položka je adresář):

```sh
drwxr-xr-x   20 ceford  staff     640 14 Oct 22:23 components
-r--r--r--    1 ceford  staff    3485 27 Oct 06:56 configuration.php
drwxr-xr-x    2 ceford  staff      64 20 Oct 14:21 files
-rw-r--r--    1 ceford  staff    6899 30 Sep 09:27 htaccess.txt
drwxr-xr-x   15 ceford  staff     480 24 Oct 12:19 images
```

## Čísla oprávnění

V zobrazení oprávnění ve tvaru 777 odpovídá každá osmičková číslice
třem písmenům pro tři různé skupiny uživatelů:

- První číslice = vlastník (vlastník položky – `ceford` ve výše uvedeném seznamu příkazového řádku)
- Druhá číslice = skupina (skupina s povoleným přístupem – `staff` ve výše uvedeném seznamu)
- Třetí číslice = ostatní (všichni ostatní na tomto počítači)

## Význam čísel

Každá osmičková číslice je součtem udělených oprávnění:
```sh
     r = Read    = 4
     w = Write   = 2
     x = Execute = 1
```

Sečtěte čísla pro jednotlivá oprávnění požadovaná danou skupinou uživatelů:

| „Osmičkové“ \# | (r) čtení | (w) zápis | (x) spuštění | Uživatel nebo skupina nebo ostatní |
|------------|--------|---------|-----------|-------------------------|
| 0          | ne     | ne      | ne        | `---` 0+0+0 = 0         |
| 1          | ne     | ne      | ano       | `--x` 0+0+1 = 1         |
| 2          | ne     | ano     | ne        | `-w-` 0+2+0 = 2         |
| 3          | ne     | ano     | ano       | `-wx` 0+2+1 = 3         |
| 4          | ano    | ne      | ne        | `r--` 4+0+0 = 4         |
| 5          | ano    | ne      | ano       | `r-x` 4+0+1 = 5         |
| 6          | ano    | ano     | ne        | `rw-` 4+2+0 = 6         |
| 7          | ano    | ano     | ano       | `rwx` 4+2+1 = 7         |

## Příklady

- 755 je rwx (vlastník), r-x (skupina) a r-x (ostatní), jinými slovy
  každý může soubor číst a spouštět, ale pouze vlastník (vy) může
  soubor měnit. Po sestavení vypadá takto: `-rwxr-xr-x`. Toto je běžné nastavení pro složky.
- 644 je rw-, r--, r--, což znamená, že soubor může číst KAŽDÝ, ale zapisovat do něj může pouze vlastník, tedy `-rw-r--r--`. Toto je běžné nastavení pro soubory.
- 777 nebo `-rwxrwxrwx` znamená, že KAŽDÝ může číst, zapisovat a spouštět LIBOVOLNÝ soubor
  <div class="alert alert-warning">
  Toto byste na svém serveru/webu **NIKDY** neměli povolit,
  pokud si nejste naprosto jisti, že víte, co děláte.
  </div>

Oprávnění se používají pro adresáře i soubory, proto můžete
vidět `drwxr-xr-x`, kde `d` označuje adresář. 

Úplné vysvětlení najdete v článku Wikipedie o
[oprávněních systému souborů](https://en.wikipedia.org/wiki/Filesystem_permissions)

*Přeložil openai.com*