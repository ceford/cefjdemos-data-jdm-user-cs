<!--
{
    "source": "https://docs.joomla.org/J4.x:User_Actions_Log",
    "title": "Protokol akc\u00ed u\u017eivatel\u016f",
    "description": " ",
    "author": ""
}
-->

## Úvod

Komponenta Protokol akcí uživatelů (com_actionlogs) poskytuje
infrastrukturu pro vytváření auditního protokolu aktivit na webu. Akce,
které se zaznamenávají, může správce webu podrobně nastavit. Rozšíření
třetích stran se mohou do komponenty připojit a přidávat vlastní zprávy
nebo umožnit systému zpracovávat standardní akce správce.

**Poznámka:** Ke komponentě Protokol akcí uživatelů mají přístup pouze
superuživatelé.

## Protokol akcí uživatelů

Zobrazení seznamu Protokolu akcí uživatelů:

- V nabídce administrace vyberte **Uživatelé → Protokol akcí uživatelů**.

![stránka seznamu protokolu akcí uživatelů](../../../cs/images/users/user-actions-log/01-user-actions-log-list.png)

Na této stránce má superuživatel celkový přehled všech aktivit uživatelů
provedených na webu.

- Exportovat vybrané jako CSV: toto tlačítko exportuje pouze položky vybrané v
  zobrazeném seznamu.
- Exportovat vše jako CSV: toto tlačítko exportuje všechny záznamy. Filtry jsou
  ignorovány.
- Smazat: toto tlačítko smaže vybrané položky.
- Vymazat protokol: toto tlačítko smaže všechny položky protokolu.
- Možnosti: konfigurační formulář pro nastavení možností protokolování.

## Možnosti

Formulář Protokol akcí uživatelů: Možnosti umožňuje superuživateli vybrat,
které události se mají zaznamenávat a zda mají data protokolu obsahovat
IP adresy.

![stránka možností protokolu akcí uživatelů](../../../cs/images/users/user-actions-log/02-user-actions-log-options.png)

## Zásuvné moduly

Systém protokolování akcí používá několik zásuvných modulů:

### Protokol akcí – Joomla

Je-li tento zásuvný modul povolen, zaznamenává základní akce uživatelů,
včetně akcí, jako je přihlášení/odhlášení, aktualizace článku nebo přidání
modulu. Zásuvný modul nemá žádné parametry.

### Systém – Protokol akcí uživatelů

Je-li tento zásuvný modul povolen, určuje počet dní, po kterých budou
protokoly smazány. Hodnota nula znamená, že protokoly nebudou nikdy
automaticky smazány.

### Soukromí – Protokoly akcí

Je-li tento zásuvný modul povolen, exportuje data protokolu akcí pro žádost
uživatele týkající se ochrany jeho soukromí.

## Modul Poslední akce

Tento modul se zobrazuje pouze superuživatelům na domovském ovládacím panelu.

![modul protokolu akcí uživatelů](../../../cs/images/users/user-actions-log/03-user-actions-log-module.png)

## Jak připojit rozšíření k systému

Tuto část můžete libovolně upravit jejím vylepšením nebo opravou.

### Instalační skript komponenty

Přidejte rozšíření do tabulky (`#__action_logs_extensions`), aby se
zobrazilo v konfiguraci Protokolu akcí uživatelů.
```php
            $extension = 'com_mycomponent';
            $db = Factory::getDbo();
            $db->setQuery(' INSERT into #__action_logs_extensions (extension) VALUES ('.$db->Quote($extension).') ' );
            try {
                // If it fails, it will throw a RuntimeException
                $result = $db->execute();
            } catch (RuntimeException $e) {
                Factory::getApplication()->enqueueMessage($e->getMessage());
                return false;
            }
```

Přidejte konfiguraci rozšíření do tabulky (`#__action_log_config`), aby
byla data vašich akcí zachycována.
```php
           $logConf = new stdClass();
            $logConf->id = 0;
            $logConf->type_title = 'transaction';
            $logConf->type_alias = $extension;
            $logConf->id_holder = 'id';
            $logConf->title_holder = 'trans_desc';
            $logConf->table_name = '#__mycomponent_transaction';
            $logConf->text_prefix = 'COM_MYCOMPONENT_TRANSACTION';

            try {
                // If it fails, it will throw a RuntimeException
                // Insert the object into the table.
                $result = Factory::getDbo()->insertObject('#__action_log_config', $logConf);
            } catch (RuntimeException $e) {
                Factory::getApplication()->enqueueMessage($e->getMessage());
                return false;
            }
```

Samozřejmě by bylo nejlepší provést kontrolu, která zajistí, že záznam
ještě neexistuje.

### Pomocná třída komponenty

V tomto příkladu se pomocná třída komponenty používá k ukládání akcí.
```php
       /**
         * Record transaction details in log record
         * @param   object  $user    Saves getting the current user again.
         * @param   int     $tran_id  The transaction id just created or updated
         * @param   int     $id  Passed id reference from the form to identify if new record
         * @return  boolean True
         */
        public static function recordActionLog($user = null, $tran_id = 0, $id = 0)
        {
                // get the component details such as the id
            $extension =  MycomponentHelper::getExtensionDetails('com_mycomponent');
            // get the transaction details for use in the log for easy reference
            $tran = MycomponentHelper::getTransaction($tran_id);
            $con_type = "transaction";
            if ($id === 0) { $type = 'New '; } else { $type = 'Update '; }

            $message = array();
            $message['action'] = $con_type;
            $message['type'] = $type . $tran->tran_type . ' - '.$tran->tran_desc . ' $' . $tran->tran_amount;
            $message['id'] = $tran->id;
            $message['title'] = $extension->name;
            $message['extension_name'] = $extension->name;
            $message['itemlink'] = "index.php?option=com_mycomponent&task=transaction.edit&id=".$tran->id;
            $message['userid'] = $user->id;
            $message['username'] = $user->username;
            $message['accountlink'] = "index.php?option=com_users&task=user.edit&id=".$user->id;

            $messages = array($message);

            $messageLanguageKey = Text::_('COM_MYCOMPONENT_TRANSACTION_LINK');
            $context = $extension->name.'.'.$con_type;

            $fmodel = MycomponentHelper::getForeignModel('Actionlog', 'ActionlogsModel');

            $fmodel->addLog($messages, $messageLanguageKey, $context, $user->id);

            return true;
        }

        /**
         * Get the Model from another component for use
         * @param   string  $name    The model name. Optional. Default to my own for safety.
         * @param   string  $prefix  The class prefix. Optional
         * @param   array   $config  Configuration array for model. Optional
         * @return object   The model
         */
        public function getForeignModel($name = 'Transaction', $prefix = 'MycomponentModel', $config = array('ignore_request' => true))
        {
            \Joomla\CMS\MVC\Model\ItemModel::addIncludePath(JPATH_ADMINISTRATOR . '/components/com_actionlogs/models', 'ActionlogsModelActionlog');
            $fmodel = \Joomla\CMS\MVC\Model\ItemModel::getInstance($name, $prefix, $config);

            return $fmodel;
        }
```

### Transakční formulář na straně klienta

Nyní, když jsou připraveny základy, stačí proces spustit. Zachycujeme
informace o transakci, která je vytvořena nebo aktualizována, a máme model
s názvem `transactionform.php`. Právě v metodě Save chceme zachytit
záznam v protokolu.
```php
       // So the code above this point checks and does what it should do and then after the successful save of the record, we check for the parameter setting to see if logging is required, we pass key elements to recordActionLog.
            $table = $this->getTable();

            if ($table->save($data) === true) {

                /* ---------------------------------------------------------------- */
                // trigger transaction log if required
                $act_log = $params->get('act_log', 0);
                if ($act_log && $table->id) {
                    // gather information and log in a new action log record
                    MycomponentHelper::recordActionLog($user, $table->id, $data['id']);
                }
                /* ---------------------------------------------------------------- */

                return $table->id;
            } else {
                return false;
            }
```

### Jazykový soubor

A konečně, abychom pomohli se seznamem protokolu akcí v administraci
Joomly, chceme v jazykovém souboru en-GB/com_mycomponent.ini nastavit
některé klíčové prvky dat, které se mají zobrazovat.
```ini
    COM_MYCOMPONENT_TRANSACTION_LINK="User {username} created a transaction ( {type} )"
```

*Přeložil openai.com*