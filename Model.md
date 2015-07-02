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

