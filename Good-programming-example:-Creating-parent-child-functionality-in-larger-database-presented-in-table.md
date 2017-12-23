Sequence and way to create good programming and test it on the fly for Peter.


1. First of all be sure that your database/table structure is OK and only contains what is needed. 
2. Create the query - with aliases and JOIN if needed - and test it in Sequel Pro: 
`SELECT
p.Sogn AS pSogn, p.Aar as pAar, 
c.Sogn AS cSogn, c.Aar as cAar
FROM ft_parents AS p RIGHT JOIN ft_children as c
ON p.Child_id = c.Parent_id WHERE c.Sogn = 'Haderslev' And c.Aar = '1921'`

3. Datalogic. Set the query up in PHP, ant dump the results - check them in the HTML output (Cmd + U) is a good way to do it. (to be loaded in the browser - in this case test.php)

`<?php `
`error_reporting(E_ALL);`
`ini_set('display_errors', 1);`

`require_once('data.php');`

`// Let's deal with our data`
`$sql = <<<EOT`
`SELECT`
    `p.Sogn AS pSogn, p.Aar AS pAar, p.id AS pId,`
    `c.Sogn AS cSogn, c.Aar AS cAar, c.id AS cId`
`FROM ft_parents AS p RIGHT JOIN ft_children as c`
`ON p.Child_id = c.Parent_id WHERE c.Sogn = 'Haderslev' AND c.Aar = '1921'`
`EOT;`

`if ($results = $mysqli->query($sql)): // Execute the query`

    `while ($row = $results->fetch_object()): // Loop through the Db results`

        `var_dump($row);`

    `endwhile;`

`endif;`

Second file represents the Dataconnection (data.php)

`<?php `
`error_reporting(E_ALL);`
`ini_set('display_errors', 1);`

`$hostname = 'localhost';`
`$username = 'username';`
`$password = 'password';`
`$database = 'database';`

`$mysqli = new mysqli($hostname, $username, $password, $database);`
    
`if ($mysqli->connect_error) {`
    `die(sprintf('Connect Error (%s) %s', $mysqli->connect_errno, $mysqli->connect_error));`
`}`

`$mysqli->set_charset("utf8");` 

4. Datamodel. Create classes so that we better can can create objects of the database rows. We are creating three classes (classes.php)

`<?php`
`abstract class RecordTypes`
`{`
    `const Master = 'master';`
    `const Child = 'child';`
    `const Orphan = 'orphan';`
`}`

`class Master`
`{`
    `public $type;`
    `public $id;`
    `public $sogn;`
    `public $aar;`
    `public $children;`

    `function __construct($row)`
    `{`
        `$this->type = RecordTypes::Master;`
        `$this->id = $row->pId;`
        `$this->sogn = $row->pSogn;`
        `$this->aar = $row->pAar;`
        `$this->children = array();`
    `}`
`}`

`class Child`
`{`
    `public $type;`
    `public $id;`
    `public $sogn;`
    `public $aar;`

    `function __construct($row)`
    `{`
        `$this->type = (is_null($row->pId)) ? RecordTypes::Orphan : RecordTypes::Child;`
        `$this->id = $row->cId;`
        `$this->sogn = $row->cSogn;`
        `$this->aar = $row->cAar;`
    `}`
`}`

5. Datalogic (new/edited) with use of classes and objects. Still dumping data.

`<?php `
`require_once('data.php');`
`require_once('classes.php');`

`// Let's deal with our data`
`$sql = <<<EOT`
`SELECT`
    `p.Sogn AS pSogn, p.Aar AS pAar, p.id AS pId,`
    `c.Sogn AS cSogn, c.Aar AS cAar, c.id AS cId`
`FROM ft_parents AS p RIGHT JOIN ft_children as c`
`ON p.Child_id = c.Parent_id WHERE c.Sogn = 'Haderslev'`
`EOT;`

`$data = array(); // set up the data store`

`if ($results = $mysqli->query($sql)): // Execute the query`

    `while ($row = $results->fetch_object()): // Loop through the Db results`

        `if (!is_null($row->pId)): // We're dealing with parent/child records`

             `// set some unique array keys`
            `$parentIndex = "master:" . $row->pId; `
            `$childIndex = "child:" . $row->cId;`

            `if (!array_key_exists($parentIndex, $data)): // do we create a new parent or grab an existing one`
                `$master = $data[$parentIndex] = new Master($row);`
            `else:`
                `$master = $data[$parentIndex];`
            `endif;`

            `$master->children[$childIndex] = new Child($row); // create a new child record`

        `else: // we're dealing with orphaned records`

            `$orphanIndex = "orphan:" . $row->cId;`
            `$data[$orphanIndex] = new Child($row); // create a new orphan record`

        `endif;`

    `endwhile;`

`endif;`

`var_dump($data);`


6. UI file that combines datalogic with a browsable userinterface

`<?php require_once('test.php'); ?>`

`<!DOCTYPE html>`
`<html lang="en">`
    `<head>`
        `<meta charset="utf-8">`
        `<meta http-equiv="X-UA-Compatible" content="IE=edge,chrome=1">`
        `<meta name="viewport" content="width=device-width; initial-scale=1.0">`

        `<title>Chris Stanyon // EE - 29074529</title>`

        `<style type="text/css">`
            `td, th { padding: 10px; }`
            `.master { background-color: red; }`
            `.child { background-color: green; }`
            `.orphan { background-color: yellow; }`
        `</style>    `
    `</head>`
    `<body>`

       `<table>`
        `<?php foreach ($data as $record): ?>`

            `<?php if ($record->type == RecordTypes::Master): // We have a parent record ?>`

                `<tr class="<?php echo $record->type ?>">`
                    `<th><?php echo $record->sogn ?></th>`
                    `<th><?php echo $record->aar ?></th>`
                `</tr>`

                `<?php foreach ($record->children as $child): // Let's deal with the children! ?>`

                    `<tr class="<?php echo $child->type ?>">`
                        `<td><?php echo $child->sogn ?></td>`
                        `<td><?php echo $child->aar ?></td>`
                    `</tr>`

                `<?php endforeach; ?>`

            `<?php else: // and finally the Orphaned records ?>`

                `<tr class="<?php echo $record->type ?>">`
                    `<td><?php echo $record->sogn ?></td>`
                    `<td><?php echo $record->aar ?></td>`
                `</tr>`

            `<?php endif; ?>`

        `<?php endforeach; ?>`
        `</table>`

    `</body>`
`</html>`
