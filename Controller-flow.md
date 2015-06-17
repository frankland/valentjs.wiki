# Controller flow

```js
import Controller from 'valent/controller';
```

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->


- [Create controller](#create-controller)
- [Set controller's application](#set-controllers-application)
- [Attach controller to url](#attach-controller-to-url)
- [Add resolve functions](#add-resolve-functions)
- [Set template](#set-template)
- [Set template url](#set-template-url)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->


## Create controller

Arguments for `constructor` are same with `ControllerModel.constructor()`
Arguments for `.src()` are same with `ControllerModel.setSource()`

```js
import Controller from 'valent/controller';

class HomeController {
  constructor() {}
}

Controller('home.index')
  .src(HomeController);
```

## Set controller's application

Arguments for `.at()` are same with `ControllerModel.setApplicationName()`

```js
import Controller from 'valent/controller';

class HomeController {
  constructor() {}
}

Controller('home.index')
  .src(HomeController)
  .at('frankland');
```


## Attach controller to url

Arguments for `.url()` are same with `ControllerModel.addUrl()`

```js
import Controller from 'valent/controller';

class HomeController {
  constructor() {}
}

Controller('home.index')
  .src(HomeController)
  .url('/home/index.html')
  .url('/home.html');
```


## Add resolve functions

Arguments for `.resovle()` are same with `ControllerModel.addResolve()`

```js
import Controller from 'valent/controller';
import User from 'models/user';

class HomeController {
  constructor() {}
}

Controller('home.index')
  .src(HomeController)
  .resolve('isLoggedIn', () => User.current());
```

## Set template

Arguments for `.template()` are same with `ControllerModel.setTemplate()`

```js
import Controller from 'valent/controller';

class HomeController {
  constructor() {}
}

Controller('home.index')
  .src(HomeController)
  .template('<div>{{ controller.name }}</div>');
```

## Set template url


Arguments for `.templateUrl()` are same with `ControllerModel.setTemplateUrl()`

```js
import Controller from 'valent/controller';

class HomeController {
  constructor() {}
}

Controller('home.index')
  .src(HomeController)
  .templateUrl('<div>{{ controller.name }}</div>');
```
