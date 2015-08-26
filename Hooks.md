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
