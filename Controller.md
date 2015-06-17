# Controllers

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

  - [Ways to register controller](#ways-to-register-controller)
  - [Add controller model](#add-controller-model)
  - [Add controller using flow](#add-controller-using-flow)
  - [Controller and template](#controller-and-template)
- [{{ controller.name }}](#-controllername-)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Ways to register controller

There are two way to register controller:

- using controller model
- using controller flow

There are no core difference between them just use as you like.

## Add controller model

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

Valent.addController(homeController);
```


## Add controller using flow
In this way you dont need to manually add controller to Valent.

```js
import Controller from 'valent/controller';

class HomeController {

}

Controller('home.index')
    .src(HomeController)
    .templateUrl('/home/index.html');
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
  <h1>{{ controller.name }}</h1>
  <button ng-click="controller.clickMe()">Click me</button>
</div>
```

In template controller's context is presented as 'controller' object. At the first look this may look is not convenient
but this is good experience. Errors that relate to undefined $scope attributes will not occur. For example when you add
`ng-model="name"` to input that is under `ng-if` and initial value is undefined.
