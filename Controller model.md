# Controller model

```js
import Controller from 'valent/controller/controller-model';
```
<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->


- [Constructor](#constructor)
- [Set controller's application](#set-controllers-application)
- [Add controller function](#add-controller-function)
- [Attach controller to url](#attach-controller-to-url)
- [Attach controller to route](#attach-controller-to-route)
- [Add resolve functions](#add-resolve-functions)
- [Set template](#set-template)
- [Set template url](#set-template-url)
- [Add url builder](#add-url-builder)
- [Add dependencies](#add-dependencies)
- [Getters](#getters)
- [Add controller model to manager](#add-controller-model-to-manager)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Constructor
`constructor(String name, ...[Resolvers])`

Options:
- name: controller name. Will be used for routing and Url serializers.
```js
import ControllerModel from 'valent/controller/controller-model';
var homeController = new ControllerModel('home.index');
```

## Set controller's application
`setApplicationName(String name)`

This is optional method. By default will be used application name which is passed to bootstrap.
```js
import ControllerModel from 'valent/controller/controller-model';
var homeController = new ControllerModel('home.index');
homeController.setApplicationName('frankland');
```

## Add controller function
`setSource(Function|Class src)`

Set controller's function that will be created as instance using `new`. If using ES6 - class.
```js
import ControllerModel from 'valent/controller/controller-model';

class HomeController {

}

var homeController = new ControllerModel('home.index');
homeController.setSource(HomeController);
```

## Attach controller to url
`addUrl(String url)`

This is simple case of `setRoute()`. Add url for this controller. RouteModel will be created automatically and override `setRoute(RouteModel route)`.
Support multiple **url** adding.
```js
import ControllerModel from 'valent/controller/controller-model';
var homeController = new ControllerModel('home.index');
homeController.addUrl('/home/index.html');
homeController.addUrl('/home.html');
```


## Attach controller to route
`setRoute(RouteModel route)`

Add RouteModel for this controller. Override model that created automatically at `addUrl(String url)`
```js
import ControllerModel from 'valent/controller/controller-model';
import RouteModel from 'valent/route/route-model';

// controller and route name should be same
var homeRoute = new RouteModel('home.index');
homeRoute.addUrl('/home/index.html');
homeRoute.addUrl('/home.html');

var homeController = new ControllerModel('home.index');
homeController.setRoute(homeRoute);
```


## Add resolve functions
`addResolve(String key, Function func) | (Object {String key: Function func})`

  NOTE: Resolvers will be added to route instance that is attached to controller. So before this method you should call `addRoute()`
  or `setRoute()` methods

Add resolvers to controller's route. Return values of resolvers functions could be Promises and resolved results will be passed as arguments to controller constructor.
Could be added in two ways.

Options for **two** arguments:

- key - resolve key
- func - resolver function. Doest not support angular like style when function is registered as array of dependencies.
```js
import ControllerModel from 'valent/controller/controller-model';
import User from 'models/user';

var homeController = new ControllerModel('home.index');
homeController.addResolve('isLoggedIn', () =>  User.current());
homeController.addResolve('ifUserHasAccess', (routeModel) => {
  var pageId = routeModel.getName();
  return  User.hasAccess(pageId);
});
```

Options for **one** argument:
 - Object of key:func as described above.

```js
import ControllerModel from 'valent/controller/controller-model';
import User from 'models/user';

var homeController = new ControllerModel('home.index');
homeController.addResolve({
  'isLoggedIn': () =>  User.current()),
  'ifUserHasAccess', (routeModel) => {
    var pageId = routeModel.getName();
    return  User.hasAccess(pageId);
  }
});
```

## Set template
`setTemplate(String template)`

    NOTE: Template will be added to route instance that is attached to controller. So before this method you should call `addRoute()`
    or `setRoute()` methods

Set template for controller's route. Will throw error if **templateUrl** was set before.

Options:
- template: if type is String - will be set as tempalte content. If type is Function - template content will be result of this function.

```js
import ControllerModel from 'valent/controller/controller-model';
import User from 'models/user';

var homeController = new ControllerModel('home.index');
homeController.setTemplate('<div>{{ controller.name }} </div>');
```

## Set template url
`setTemplateUrl(String templateUrl)`

  NOTE: Template will be added to route instance that is attached to controller. So before this method you should call `addRoute()`
  or `setRoute()` methods

Set templateUrl for controller's route.  Will throw error if **template** was set before.

```js
import ControllerModel from 'valent/controller/controller-model';
import User from 'models/user';

var homeController = new ControllerModel('home.index');
homeController.setTemplateUrl('/templates/home.html');
```

## Add url builder
Description will be added when UrlSerializer and UrlStruct will be added to Valent


## Add dependencies
Deprecated

## Getters

- getName()
- hasApplication()
- getApplicationName()
- getSource()
- getRoute()
- hasRoute()

## Add controller model to manager
```js
import ControllerModel from 'valent/controller/controller-model';
import Valent from 'valent';

class HomeController {
    constructor() {}
}

var homeController = new ControllerModel('home.index');

homeController.setSource(HomeController);
homeController.addUrl('/home/index.html');

Valent.addController(homeController);
```
