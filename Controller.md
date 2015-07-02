Controllers are the "entrypoint" of all of your pages. The URL routing `/foo/bar` will create a new `FooController` and call its function `actionBar()`.

## Actions
Actions are simply functions in a controller. As described above, `example.com/foo/bar` will invoke `actionBar()`.

```PHP
<?php

class FooController extends Controller
{
  public function actionBar()
  {
    $this->render('bar');
  }
}
```

In the case that URL parameters are given (such as `example.com/foo/bar?x=1&y=2`), you can catch those as required or optional variables in parameters:

```PHP
public function actionBar($x, $y = 0)
{
  // do something with $x and/or $y...
  $this->render('bar');
}
```

In the example above, `y` is an optional URL parameter, and `x` is required. If you don't provide `x` in the URL parameters, Nin will generate an error.

## beforeAction($action)
This is a function that will get called before the actual action. You can override this and return an action name that it will route to. By default, it simply returns its input parameter `$action`, indicating that the action called `$action` should be run. (For example, if this function returns `'foo'`, `actionFoo()` will be used.)

```PHP
<?php

class FooController extends Controller
{
  public function beforeAction($action)
  {
    return 'page';
  }

  public function actionPage()
  {
    // this will always be the called action for this controller
  }
}
```

## displayError($error)
You can call this function to display an error message.