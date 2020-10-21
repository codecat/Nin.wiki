The configuration for Nin is passed in the `nf_begin` function in `index.php`. Because of this reason, it is advisable to call `nf_begin` like this:

```PHP
nf_begin(__DIR__, include('config.php'));
```

Then, you could put `config.php` in `.gitignore` and possibly make a `config.example.php` file for MySQL settings and such.

The array you pass to `nf_begin` will be merged with the default config, and Nin will use that merged array to define its behaviour.

## `nf.php`
All default settings can be found in `nf.php` in the framework sources. This is the very first file you include. The configuration is held in the `$nf_cfg` global array.

## `paths`
Settings for paths. Normally, you wouldn't need to change this, unless you want different folder names for `controllers`, `views`, etc.

Here's an example. Note, you don't have to pass every option, this is just listing the defaults:

```PHP
nf_begin(__DIR__, array(
  'paths' => array(
    'base' => '/',
    'controllers' => 'controllers',
    'views' => 'views',
    'models' => 'models',
    'components' => 'components',
    'i18n' => 'i18n',
    'validators' => 'validators',
  )
);
```

So, this array has the following keys:

* `base` (string) The base path. If your site resides in a different path such as `example.com/website/`, you should set this to `/website/`.
* `controllers` (string) The name of the controllers folder to be used for searching controllers.
* `views` (string) The name of the views folder to be used for searching views.
* `models` (string) The name of the models folder to be used for searching models.
* `components` (string) The name of the components folder to be used for searching components.
* `i18n` (string) The name of the internationalization folder to be used for translation tables.
* `validators` (string) The name of the validators folder to be used for searching validators.

## `routing`
This is the configuration of URL routing.

* `preferRules` (boolean) Prefer to use defined routing rules before trying basic `controller/action` rules.
* `rules` (array) The routing rules you want to use. This should be an array with the keys set to regex strings matching a URL, and their values set to the resulting routed path in the form of `controller/action`. The value can use `$1` strings to replace groups matched in the regex.

    For example, if we want to add the username to the end of the URL, such as `example.com/john`, and route it to `user/view`:

    ```PHP
    nf_begin(__DIR__, array(
      'routing' => array(
        'rules' => array(
          // route to: UserController::actionView($username)
          '/^\\/(?<username>[A-Za-z0-9]+)/' => 'user/view'
        )
      )
    ));
    ```

## `index`
Define what the default entry points are. By default, the url `example.com/` will route to `index/index`, and `example.com/foo` will route to `foo/index`. You can change the default controller name and the action name here.

* `controller` (string) The default controller name to use when no controller is given in routing.
* `action` (string) The default action name to use when no action is given in routing.

## `validation`
Various validation settings.

* `regex_controllers` (string) The regex used for validating a controller name is valid.
* `regex_actions` (string) The regex used for validating an action name is valid.
* `parameters_exclusive` (boolean) Whether to set a model's parameters exclusively or inclusively. Defaults to being exclusive.

    Exclusive means that when using `setParameters()` (or simply setting the `parameters` property of the model), it will look through the model validation rules first, and only apply keys that aren't marked with the `unsafe` validator.

    Setting the parameters inclusive means that all parameters will be set regardless of validation rules, unless the rule is marked with the `unsafe` validator.

    *(This might eventually change to a per-model setting in a future update, if needed.)*

## `db`
Database settings.

* `class` (string) The type of database to connect to. Currently only `MySQL` is available.
* `options` (associative array)
  * `hostname` (string) The hostname to connect to.
  * `username` (string) The username to use for authentication.
  * `password` (string) The password to use for authentication.
  * `database` (string) The database to use.

## `cache`
Caching settings when using `nf_cache()`.

* `class` (string) The type of caching to use. Currently the available options are `APC`, `APCu`, and `PhpRedis`. When you're not hosting a Redis server, the recommended type is `APCu`. When no class is provided (the default), `Dummy` is used which only caches data for individual requests.
* `options` (associative array) Options specific to the type of caching used.
  * For APC and APCu:
    * `prefix` (string) The prefix to use for caching keys. The default is `"nin_"`.
  * For PhpRedis:
    * `host` (string) The hostname to connect to. By default, this is `"127.0.0.1"`.
    * `port` (int) The port to connect to. By default, this is `6379`.
    * `database` (int) The database number to use when connecting. Defaults to 0.
    * `password` (string) The password to use when connecting.
    * `timeout` (float) Connection timeout in seconds.
    * `retry_interval` (int) Retry interval in milliseconds.

## `params`
Additional parameters you might find helpful to be in a configuration file. This is entirely up to the developer.

When putting a key/value pair inside of this array, you can get the value by using the `nf_param` function, like this:

```PHP
nf_begin(__DIR__, array(
  'params' => array(
    'title' => 'My Super Cool Website'
  )
));
```

```PHP
echo '<h1>' . nf_param('title') . '</h1>';
```