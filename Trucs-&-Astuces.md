# Bootstrap

## Renseigner les champs du formulaire modal (myModal)

* mettre l'attibut ```data-bs``` sur le tag que tu souhaites avoir dans ton Form Modal

    ```HTML
    <h4  data-bs class="modal-title" id="jform_campagne_nom" name="jform_campagne[nom]" id="modalLabel"></h4>
    ```

* ainsi la value sera lu par la fonction ``` openModal = function (srcElement,desElement,formName) ```

## RenderMessages

Affiche la boite de message jommla.

```JS  Joomla.renderMessages( {"error": [response.message]} );```

liste des paramètres :

```JS
 * @param   {object}  messages JavaScript object containing the messages to render.
 *          Example:
 *          const messages = {
 *              "message": ["This will be a green message", "So will this"],
 *              "error": ["This will be a red message", "So will this"],
 *              "info": ["This will be a blue message", "So will this"],
 *              "notice": ["This will be same as info message", "So will this"],
 *              "warning": ["This will be a orange message", "So will this"],
 *              "my_custom_type": ["This will be same as info message", "So will this"]
 *          };
 * @param  {string} selector The selector of the container where the message will be rendered
 * @param  {bool}   keepOld  If we shall discard old messages
 * @param  {int}    timeout  The milliseconds before the message self destruct
```

Source : media\system\js\messages.js

# Web Asset Manager.

## Chargement des JS

Avec le paramètre _defer_, Le navigateur télécharge le script en parallèle du parsing HTML, mais n'exécute le script qu'après que tout le DOM est construit — juste avant l'événement DOMContentLoaded.

```XML
{
      "name": "datatables",
      "type": "script",
      "uri": "com_gdadhesions/js/datatables.min.js",
      "attributes": { "defer": true }
    }
```

Attention : si vous initialisez DataTables dans un script chargé sans _defer_, ce script pourrait s'exécuter avant que DataTables soit chargé. Dans ce cas, il faut soit ajouter _defer _sur les deux, soit déclarer une dépendance dans _joomla.asset.json_

```XML
{
  "name": "com_gdadhesions.campagne",
  "type": "script",
  "uri": "com_gdadhesions/campagne.js",
  "dependencies": ["datatables"]
}
```

##


Passer les Valeur dans JS avec cette function PHP :
```PHP
    Text::script('COM_GDADHESIONS_DRAG_DROP');
    Text::script('COM_GDADHESIONS_SELECT_FILE');
```

ensuite les utiliser dans le JS :
```JS
    alert(Joomla.Text._('COM_GDADHESIONS_DRAG_DROP'));
```

# Joomla

## Creer la boite pour les messages  aux utilisateurs 

```PHP
use Joomla\CMS\Factory;

$html = 'Message';
Factory::getApplication()->enqueueMessage($html, 'warning');
```
Source : [Displaying User Messages in Joomla: A Comprehensive Guide](https://digitalsoftware.co/2025/02/17/displaying-user-messages-in-joomla-a-php-javascript-guide/)

## tester si la clé existe ou pas en base:

```PHP
    $query = $db->getQuery(true)
        ->select('COUNT(*)')
        ->from($db->quoteName('#__users'))
        ->where($db->quoteName('email') . ' = ' . $db->quote($email));
    $db->setQuery($query);
    $exists = (int) $db->loadResult() > 0;

    echo new JsonResponse(['exists' => $exists]);
```



