# Directives

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->


- [Using directive model](#using-directive-model)
- [Using directive flow](#using-directive-flow)
- [Directive controller's constructor arguments](#directive-controllers-constructor-arguments)
- [Destructor](#destructor)
- [Directive params](#directive-params)
- [Dependencies between directives](#dependencies-between-directives)
- [Directive pipes](#directive-pipes)
- [Access to dircetive DOM element](#access-to-dircetive-dom-element)
- [Require method](#require-method)
- [Debug](#debug)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->



There are two way to register directive:

- using directive model
- using directive flow

There are no core difference between them just use as you like.

## Using directive model

```js
import DirectvieModel from 'valent/directive/directive-model';
import Valent from 'valent';

class HelloWorldController {
    constructor(params, pipes) {
    }
}

var helloWorldDirective = new DirectvieModel('hellow-world');

helloWorldDirective.setController(HomeController);
helloWorldDirective.setTemplate('<div>...</div>');

Valent.addDirective(helloWorldDirective);
```

Usage in templates:
```html
<hello-world></hello-world>
```


## Using directive flow
In this way you dont need to manually add directive to Valent.

```js
import Directive from 'valent/directive';

class HelloWorldController {
    constructor(params, pipes) {
    }
}

Directive('hello-world')
    .controller(HomeController)
    .template('<div>...</div>');
```

## Directive controller's constructor arguments

There are always two arguments:

- DirectiveParams
- Pipes

## Destructor
`.desctructor()`

If this method exists - will be called after controller's scope destroyed.

```js
import Directive from 'valent/directive';

class HelloWorldController {
    constructor(params, pipes) {
    }

    desctructor() {

    }
}

Directive('hello-world')
    .controller(HomeController)
    .template('<div>...</div>');
```


## Directive params

Configured directive parameters are available through DirectiveParams.

```js
import Directive from 'valent/directive';

class HelloWorldController {
    constructor(params, pipes) {
        // get current value
        this.name = params.get('name');

        // add watcher for this param
        params.watch('name', (name) => this.name = name);
    }

    desctructor() {

    }
}

Directive('hello-world')
    .controller(HomeController)
    .template('<div>...</div>')
    .scope({
        name: '='
    });
```
If try to get or start watching param that is not configured - error will be thrown.

## Dependencies between directives

To get access to required directives `.require(...controllers)` methods should be implemented at directive controller.

## Directive pipes

Here will be link to separated wiki page :)

## Access to dircetive DOM element
`.link(DOM element, Object attrs)`

Will be called if exists.

Arguments:
- element: root DOM element from directive template
- attrs: object of all atributes that are added to directive in template

## Require method

To get access to required directives `.require(...controllers)` methods should be implemented at directive controller.
```js
class HelloWorldController {
  constructor() {}
  requrie(ngModel, panelRow) { }
}
```


## Debug

There are two ways to enable debug mode:

- As controller attribute. In this case debug mode will be enabled **for all directives** with the same name
```js
class HelloWorldController {
  constructor() {
    this.debug = true;
  }
}
```

- As directive params. In this case debug mode will be enabled **for certain** directive**
```html
<hello-world debug="true"></hello-world>
```

In debug mode each change in controller's view will be logged to console.

HERE WILL BE SCREENSHOOT
