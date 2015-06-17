# Controllers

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



## Controller model methods

#### constructor(String name, ...[Resolvers])
Options:
- name: controller name. Will be used for routing and Url serializers.
   
#### setApplicationName(String name)
This is optional method. By default will be used application name which is passed to bootstrap.

#### setSource(Function|Class src)
Set controller's function that will be created as instance using `new`. If using ES6 - class.

#### addUrl(String url)
Add url for this controller. RouteModel will be created automatically and override `setRoute(RouteModel route)`.
Support multiple **url** adding.

#### setRoute(RouteModel route)
Add RouteModel for this controller. Override model that created automatically at `addUrl(String url)`

### addResolve(String key, Function func) | (Object {String key: Function func})
Add resolvers to controller's route. Return values of resolvers functions will be passed to controller constructor
Could be added in two ways. 
Options for two arguments:

- key - resolve key
- func - resolver function. Doest not support angular like style when function is registered as array of dependencies. 

Options for one argument:
 - Object of key:func as described above.
 
 
#### setTemplate(String template)
Set template for controller's route. Will throw error if **templateUrl** was set before.

#### setTemplateUrl(String templateUrl)
Set templateUrl for controller's route.  Will throw error if **template** was set before.

#### urlBuilder()
Description will be added when UrlSerializer and UrlStruct will be added to Valent

### addDependency()
Deprecated

#### Getters

- getName()
- hasApplication()
- getApplicationName()
- getSource()
- getRoute()
- hasRoute()
