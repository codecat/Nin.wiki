In Nin, hooks can be used to modify behavior in framework code, and are available since 1.0.12. For example, you could set a global `beforeAction` like is already available for individual controllers, but make it act on every controller.

Hooks are defined in the config, like so:

```PHP
nf_begin(__DIR__, array(
  'hooks' => array(
    'before-action' => function($params) {
      return $params[0]; // Don't change action name
    }
  )
));
```

### `uri`
This hook gets called before the request URI gets passed on to the router. This lets you modify the raw uri before the router does anything with it.

**Parameters:**

* `$params[0]` is the uri as a string.

**Return value:** This should either be null to not do anything, or a string to modify the uri.

### `before-action`
This hook gets called before every action, just like `beforeAction()` in controllers. It also has the same parameters and return value.

**Parameters:**

* `$params[0]` is the requested action name as a string.

**Return value:** This should return null to continue and don't do anything, false to stop execution, or a string to modify the action it will run.
