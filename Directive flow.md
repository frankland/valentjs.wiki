# Directive flow

```js
import Directive from 'valent/directive';
```

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->


- [Create directive](#create-directive)
- [Set directive's application](#set-directives-application)
- [Set template](#set-template)
- [Set template url](#set-template-url)
- [Set transclude](#set-transclude)
- [Set directive params](#set-directive-params)
- [Set directive require](#set-directive-require)
- [Set directive restrict](#set-directive-restrict)
- [Set directive pipes](#set-directive-pipes)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->


## Create directive

Arguments for `constructor` are same with `DirectiveModel.constructor()`
Arguments for `.src()` are same with `DirectiveModel.setSource()`

```js
import Directive from 'valent/directive';

class HelloWorldController {
  constructor() {}
}

Directive('hello-world')
  .controller(HelloWorldController);
```

## Set directive's application

Arguments for `.at()` are same with `DirectiveModel.setApplicationName()`


## Set template

Arguments for `.template()` are same with `DirectiveModel.setTemplate()`

```js
import Directive from 'valent/directive';

class HelloWorldController {
  constructor() {}
}

Directive('hello-world')
  .controller(HelloWorldController)
  .template('<div>...</div>');
```

## Set template url

Arguments for `.templateUrl()` are same with `DirectiveModel.setTemplateUrl()`

```js
import Directive from 'valent/directive';

class HelloWorldController {
  constructor() {}
}

Directive('hello-world')
  .controller(HelloWorldController)
  .templateUrl('/partials/directives/hello-world.html');
```

## Set transclude

Arguments for `.transclude()` are same with `DirectiveModel.setTransclude()`

```js
import Directive from 'valent/directive';

class HelloWorldController {
  constructor() {}
}

Directive('hello-world')
  .controller(HelloWorldController)
  .transclude(true);
```

## Set directive params

Arguments for `.scope()` are same with `DirectiveModel.setScope()`

```js
import Directive from 'valent/directive';

class HelloWorldController {
  constructor() {}
}

Directive('hello-world')
  .controller(HelloWorldController)
  .scope({
    name: '=',
    emptyText: '@',
    done: '&'
  });
```

## Set directive require

Arguments for `.require()` are same with `DirectiveModel.require()`

```js
import Directive from 'valent/directive';

class HelloWorldController {
  constructor() {}
}

Directive('hello-world')
  .controller(HelloWorldController)
  .require('ng-model');
```

## Set directive restrict

Arguments for `.restrict()` are same with `DirectiveModel.setRestrict()`

```js
import Directive from 'valent/directive';

class HelloWorldController {
  constructor() {}
}

Directive('hello-world')
  .controller(HelloWorldController)
  .restrict('A');
```

## Set directive pipes

Arguments for `.pipes()` are same with `DirectiveModel.setPipes()`

```js
import Directive from 'valent/directive';

class TogglePipe() {}
class ListPipe() {}

class HelloWorldController {
  constructor() {}
}

Directive('hello-world')
  .controller(HelloWorldController)
  .pipes({
    toggle: TogglePipe,
    items: ListPipe
  });
```
