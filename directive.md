<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->


- [Directives](#directives)
  - [Using directive model](#using-directive-model)
  - [Using directive flow](#using-directive-flow)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Directives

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

Usage in tempaltes:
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
