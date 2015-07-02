A model represents a row in a table of a MySQL database. For example, if you have a MySQL database that looks like this:

```SQL
CREATE TABLE `messages` (
`ID`  int(11) NOT NULL AUTO_INCREMENT ,
`User`  int(11) NOT NULL ,
`Time`  int(11) NOT NULL ,
`Message`  varchar(255) NOT NULL ,
PRIMARY KEY (`ID`)
);

CREATE TABLE `users` (
`ID`  int(11) NOT NULL AUTO_INCREMENT ,
`Name`  varchar(255) NOT NULL ,
PRIMARY KEY (`ID`)
);
```

You would create two files to create two models for each of these tables. Here is `models/Message.php`:

```PHP
<?php

class Message extends Model
{
  public static function tablename()
  {
    return 'messages';
  }
}
```

And here is `models/User.php`:

```PHP
<?php

class User extends Model
{
  public static function tablename()
  {
    return 'users';
  }
}
```

Fairly basic. These classes will allow you to insert rows, update rows, delete rows, and select rows. The process of which is described below.

Once you have a model object, you can access the columns like this:

```PHP
// get a message from the database
$msg = Message::findByPk(1);
echo $msg->Message;

// censor bad words
$msg->Message = str_replace('shit', '****', $msg->Message);
$msg->save();
```

## static `findByPk($pk)`
Get an object by its primary key. A simple example is:

```PHP
$msg = Message::findByPk(1);
echo $msg->Message;
```

## static `findByAttributes($attributes)`
Get an object by the given attributes array. The keys in the array represent column names, and the values represent the column values. In our database example above, you can get a single Message based on the User column, like this:

```PHP
$msg = Message::findByAttributes(array(
  'User' => 1
));
echo 'Your first message: ' . $msg->Message;
```

## static `findAllByAttributes($attributes, $options)`
Get an array of objects by the given attributes array. This works the same as with `findByAttributes`, except it returns all rows as an array instead of a single one.

```PHP
$messages = Message::findAllByAttributes(array(
  'User' => 1
));
foreach($messages as $msg) {
  echo $msg->ID . ': ' . $msg->Message;
}
```

This function also takes an `$options` array. Currently, this only supports the `order` key, so that you can sort the objects differently. For example, to sort on the primary key descending, you do:

```PHP
$messages = Message::findAllByAttributes(array(
  'User' => 1
), array(
  'order' => 'desc'
));
```

## static `findAll($options)`
Get all rows in the table and return them as objects. This accepts an `$options` argument, which acts the same as the `findAllByAttributes` function.

## static `countByAttributes($attributes)`
Count how many rows match the given attributes in the `$attributes` array, which acts the same as in `findAllByAttributes`.

## static `findByQuery($query, $params)`
Perform the given `$query` on the database and return the first result. If the optional `$params` argument is a given array, it will use that to generate the parameters for the query, where the keys of the array will be replaced in the query with the values of the array, encoded. For example:

```PHP
$search = 'hey';
$msg = Message::findByQuery('SELECT * FROM `messages` WHERE `Message` LIKE :tm', array(
  ':search' => '%' . $search . '%'
));
echo $msg->Message;
```

The query in the example above will be executed as `SELECT * FROM ``messages`` WHERE ``Message`` LIKE '%hey%'`

## static `findAllByQuery($query, $params, $options)`
The same as `findByQuery`, except returns multiple rows. Also accepts an optional `$options` array, but this is not used at the moment.

## static `countByQuery($query, $params)`
A combination of `findByQuery` and `countByAttributes`. Counts how many rows are returned by the query and returns the result.

## `save()`
Saves any changes made to the model into the database. If this is a new object and it hasn't been added to the database yet, it will call `insert()`. Returns `true` if succeeded, or `false` if there was some error.

## `insert()`
Insert the row into the database. If the object that you call this on is already in the database, it will simply create yet another row, and update the primary key value with the newly inserted primary key. Returns `true` if succeeded, or `false` if there was some error.

## `remove()`
Removes the row from the database. This will do nothing if the row never came from the database or was never inserted. Returns `true` if succeeded, or `false` if there was some error.

## `setParameters($params)`
Sets all keys and values based on the given array. This is especially useful when using [Active Forms](Active-Forms). You can also invoke this function by simply setting the `parameters` property, as the magic setter will always look for `set`-prefixed functions first. For example:

```PHP
$msg = new Message();
$msg->parameters = $_POST['Message'];
$msg->User = Nin::uid();
if($msg->validate()) {
  $msg->save();
}
```