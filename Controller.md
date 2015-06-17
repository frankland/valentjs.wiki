# Controllers

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->


- [Ways to register controller](#ways-to-register-controller)
- [Using controller model](#using-controller-model)
- [Using controller flow](#using-controller-flow)
- [Controller and template](#controller-and-template)
- [Constructor arguments](#constructor-arguments)
- [Destructor](#destructor)
- [Debug](#debug)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Ways to register controller

There are two way to register controller:

- using controller model
- using controller flow

There are no core difference between them just use as you like.

## Using controller model

```js
import ControllerModel from 'valent/controller/controller-model';
import Valent from 'valent';

class HomeController {
    constructor() {
    }
}

var homeController = new ControllerModel('home.index');

homeController.setSource(HomeController);
homeController.addUrl('/home/index.html');
homeController.setTemplat('<div>...</div>');

Valent.addController(homeController);
```


## Using controller flow
In this way you dont need to manually add controller to Valent.

```js
import Controller from 'valent/controller';

class HomeController {

}

Controller('home.index')
    .src(HomeController)
    .url('/home/index.html')
    .template('<div>...</div>');
```

## Controller and template


```js

class HomeController {
    constructor() {
        this.name = 'Valent';
    }

    clickMe() {
        this.name = 'Clicked';
    }
}
```

```html
<div>
  <span>{{ controller.name }}</span>
  <button ng-click="controller.clickMe()">Click me</button>
</div>
```

In template controller's context is presented as 'controller' object. At the first look this may look is not convenient
but this is good experience. Errors that relate to undefined $scope attributes will not occur. For example when you add
`ng-model="name"` to input that is under `ng-if` and initial value is undefined.


## Constructor arguments

By default - there are no arguments. But if there are added resolvers to route that attached to controller - resolvers results will be passed to
controller constructor. If any of these dependencies are promises, the router will wait for them all to be resolved or one to be rejected before the controller is instantiated. If all the promises are resolved successfully, the values of the resolved promises are injected and **routeChangeSuccess** event is fired. If any of the promises are rejected the **routeChangeError** event is fired.
Angular doc about route resolve.

## Destructor
`.desctructor()`

If this method exists - will be called after controller's scope destroyed.
```js
import Controller from 'valent/controller';

class HomeController {
  constructor() {

  }

  destructor() {

  }
}

Controller('home.index')
    .src(HomeController);
```


## Debug

If in controller's constructor **debug** attribute was set to true - debug mode will be enabled.

```js
class HomeController {
  constructor() {
    this.debug = true;
  }
```

In debug mode each change in controller's view will be logged to console.

HERE WILL BE SCREENSHOOT
