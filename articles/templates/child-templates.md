<!--
{
    "source": "https://docs.joomla.org/J4.x:Child_Templates",
    "title": "Pod\u0159\u00edzen\u00e9 \u0161ablony",
    "description": " ",
    "author": ""
}
-->

## Úvod

Podřízené šablony používají všechny soubory nadřazených šablon kromě
souborů se stejným názvem, které umístíte do podřízené šablony. Soubory
podřízené šablony nejsou ovlivněny aktualizacemi Joomly. Do podřízené
šablony tedy můžete umístit vlastní soubor index.php a nechat jej
zobrazovat něco zcela odlišného od výchozí šablony, například další
pozice modulů nebo alternativní přepsání rozšíření.

Příklad: předpokládejme, že chcete, aby některé vaše stránky používaly
modré téma s výchozími barvami šablony Cassiopeia a jiné stránky zelené
téma. Snadným způsobem, jak toho dosáhnout, je podřízená šablona, která
používá vlastní šablonu stylů user.css,

## Praktický příklad

Začněte v nabídce **Systém → Panel šablon → Šablony webu**

- Vyberte *Cassiopeia – Podrobnosti a soubory*.
- Vyberte tlačítko *Vytvořit podřízenou šablonu*.
- Vyplňte dialogové okno podřízené šablony a vyberte tlačítko Vytvořit
  podřízenou šablonu:

![formulář pro vytvoření podřízené šablony](../../../en/images/templates/child-templates/01-child-templates-create-green.png)

Výběr položky Cassiopeia – Výchozí v poli Další styly šablony se zdá být
zbytečný (je to chyba?).

- Vyberte z panelu nástrojů možnost *Zavřít* a zavřete formulář nadřazené šablony.
- Ze seznamu šablon vyberte novou šablonu *Cassiopeia_green – Podrobnosti a soubory*.

V této fázi existuje struktura složek, ale pouze jeden soubor:
templateDetails.xml. Tento soubor můžete změnit, pokud chcete změnit
některé aspekty konfigurace šablony, například přidat nebo odebrat
pozice šablony.

### Vytvoření souboru user.css

- Na panelu nástrojů vyberte tlačítko *Nový soubor*.
- Ve formuláři *Vytvořit nebo nahrát nový soubor* se ujistěte, že jste vybrali
  složku `css`
- Jako název souboru zadejte `user`. NEPŘIDÁVEJTE příponu!
- Vyberte typ souboru `.css`.
- Vyberte tlačítko *Vytvořit*.

![formulář pro vytvoření souboru user.css podřízené šablony](../../../en/images/templates/child-templates/02-child-templates-create-green-user-css.png)

Soubor user.css je prázdný a připravený k zadání vlastních stylů.
Pro začátek zeleného tématu zadejte následující:
```css
    .container-header {
      background-color: darkgreen;
      background-image: none;
    }
    h1, h2, h3, h4, h5, h6 {
      color: darkgreen;
    }
    .h1, .h2, .h3, .h4, .h5, .h6 {
      color: darkgreen;
    }
    a, a:hover, a:focus {
      color: darkgreen;
    }
    .btn-info {
        background-color: darkgreen;
        border-color: #30638d;
        color: #fff;
    }
    .btn-primary, .btn-primary:focus, .btn-primary:hover {
        background-color: darkgreen;
        border-color: var(--cassiopeia-color-hover);
    }

    .btn-check:focus + .btn-info, .btn-info:focus, .btn-info:hover {
        background-color: darkgreen;
        border-color: #264f71;
        color: #fff;
    }
```

Později se možná budete muset k tomuto souboru user.css vrátit a přidat
další styly.

- Vyberte *Uložit a zavřít* nebo samostatně *Uložit* a poté *Zavřít soubor*.
- Výběrem možnosti *Zavřít* zavřete formulář Přizpůsobit.

### Položka nabídky

V této fázi je zapotřebí položka nabídky, aby bylo možné podřízenou
šablonu používat. Nová instalace Joomly 4 má hlavní nabídku v pozici
pravého postranního panelu s jednou položkou. To se zdá být vhodné
místo pro novou položku nabídky.

- V nabídce administrátora vyberte **Nabídky → Hlavní nabídka**.
- Na panelu nástrojů vyberte tlačítko *Nový*.
- Zadejte vhodný název, v tomto případě se hodí *Zvýrazněné články – zelené*.
- Vyberte tlačítko **Typ položky nabídky → Vybrat**.
- V dialogovém okně Typ položky nabídky vyberte typ položky nabídky –
  v tomto příkladu Zvýrazněné články.
- V poli formuláře *Styl šablony* vyberte *cassiopeia_manual – Výchozí*.

![formulář úprav položky nabídky podřízené šablony](../../../en/images/templates/child-templates/03-child-templates-create-green-menu-item.png)

- Pro účely následujícího snímku obrazovky bylo rozvržení blogu
  nastaveno na hodnoty Počáteční články: 0, Úvodní články: 3 a Směr
  více sloupců: vodorovně.

### Zobrazení webu

- Na domovské stránce webu vyberte nově vytvořenou položku nabídky.

![web zobrazující šablonu s vlastním zeleným tématem](../../../en/images/templates/child-templates/04-child-templates-green-site-result.png)

### Úprava stylu

- V nabídce administrátora vyberte **Systém → Panel šablon → Styly šablon webu**.
- Ze seznamu stylů vyberte *Cassiopeia_green – Výchozí*.
- Změňte název stylu na *Cassiopeia Green*. Tím se pouze upraví
  název, jak se zobrazuje v seznamech.
- Vyberte *Uložit a zavřít*.

*Přeloženo webem openai.com*