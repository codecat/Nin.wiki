Modules can be created in order to create another subset of controllers. The way this works is by creating subfolders inside of the code folders.

For example, the URL `example.com/test/foo/bar` will first check if there's a `test` folder inside of the `controllers` folder. Then, it will do the same for `foo`, and if there is no such folder, it will use `foo` as the controller name, and `bar` as the action name.

For the above example, that means that `controllers/test/foo.php` will be used as the controller filename, and `actionBar()` will be called on an object of call `FooController`.

This also allows you to create subfolders for views. For example, the following code inside of the above `FooController` will use `views/test/foo/view.php` as its view:

```PHP
<?php

class FooController extends Controller
{
  public function actionBar()
  {
    $this->render('view');
  }
}
```

It is worth noting that it will still use `views/layout.php` as its layout by default, since that's what's set in the controller by default. To change this, you could change `$this->layout` to some other filename.

The same module subfolder idea also works for models, components, and validators. So for example, `models/test/User.php` is accessible from the `test` module.