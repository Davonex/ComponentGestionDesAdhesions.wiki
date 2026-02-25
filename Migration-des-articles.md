Example des script qui permet  migree des article de l'ancien site Joomla vers une nouvelle version !

```PHP
// Exemple conceptuel pour Joomla 6
use Joomla\CMS\Factory;

$db_old = new PDO('mysql:host=xxx;dbname=old_site','user','pass');
$db_new = Factory::getContainer()->get('DatabaseDriver');

$articles = $db_old->query("SELECT * FROM jos_content")->fetchAll();

foreach ($articles as $a) {
    $query = $db_new->getQuery(true);
    $columns = ['title','alias','introtext','fulltext','state','catid','created','created_by'];
    $values  = [
        $db_new->quote($a['title']),
        $db_new->quote($a['alias']),
        $db_new->quote($a['introtext']),
        $db_new->quote($a['fulltext']),
        1,
        2, // à adapter
        $db_new->quote($a['created']),
        0
    ];

    $query
      ->insert($db_new->quoteName('#__content'))
      ->columns($db_new->quoteName($columns))
      ->values(implode(',', $values));

    $db_new->setQuery($query)->execute();
}```