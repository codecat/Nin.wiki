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

## `render($view, $options)`
Render a view, which can additionally be wrapped around a layout. First, this function calls `renderPartial($view, $options)`, documented below. It takes the result of that function and, if a layout file exists, feeds it into the layout as `$content`. If a layout file does not exist, it simply echoes the content.

A simple example looks like this:

```PHP
public function actionFoo()
{
  $this->render('foo');
}
```

As you can see, the `$options` argument is optional. If you pass an array to `render()`, those keys/values will be exported as PHP variables in the view. For example:

```PHP
public function actionFoo($id)
{
  $foo = Foo::findByPk($id);
  $this->render('foo', array(
    'foo' => $foo
  ));
}
```

In the view, you will then be able to use `$foo`.

The layout file is decided by the `$layout` property in the controller. This defaults to `views/layout.php`. If you need to change the layout file, do it in the constructor, like so:

```PHP
public function __construct()
{
  $this->layout = 'views/other-layout.php';
}
```

## `renderPartial($view, $options)`
The arguments to this function are the same as with `render()`, except that it will not echo, nor will it wrap a layout around it. As described before, `render()` uses this function to render its view into the layout.

This function is useful if you want to render multiple views inside of another view, for example.

## `registerCSS($filename)`
Registers a CSS file for inclusion in the head. This is useful to only include certain CSS or JS files (also see `registerJS`) in a certain action or controller.

```PHP
public function actionEditor()
{
  $this->registerCSS('/bower_components/editor/editor.css');
  $this->registerJS('/bower_components/editor/editor.js');
  $this->render('editor');
}
```

To get this working in your layout, simply echo the `$head` variable inside of the `<head>` tag in your layout.

## `registerJS($filename)`
Same as `registerCSS`, except for Javascript files.

## `beforeAction($action)`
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

## `displayError($error)`
You can call this function to display an error message. Essentially, this is the same as calling `$this->render('/error', array('error' => $error));`.

```PHP
public function actionFoo($id)
{
  $foo = Foo::findByPk($id);
  if(!$foo) {
    $this->displayError('No Foo found.');
    return;
  }
  // ...
}
```