# Directive model

```js
import Directive from 'valent/directive/directive-model';
```
<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->


- [Constructor](#constructor)
- [Set controller's application](#set-controllers-application)
- [Add controller function](#add-controller-function)
- [Set template](#set-template)
- [Set template url](#set-template-url)
- [Add directive params](#add-directive-params)
- [Dependencies between directives](#dependencies-between-directives)
- [Directive transclude](#directive-transclude)
- [Set directive restrict](#set-directive-restrict)
- [Set directive's pipes](#set-directives-pipes)
- [Getters](#getters)
- [Add directive model to manager](#add-directive-model-to-manager)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->


## Constructor
`constructor(String name)`

Options:
- name: directive name. Dont need to use camelCase like in angular.

```js
import DirectiveModel from 'valent/directive/directive-model';
var helloWorldDirective = new DirectiveModel('hello-world');
```

## Set controller's application
`setApplicationName(String name)`

This is optional method. By default will be used application name which is passed to bootstrap.
```js
import DirectiveModel from 'valent/directive/directive-model';
var helloWorldDirective = new DirectiveModel('hello-world');
helloWorldDirective.setApplicationName('frankland')
```

## Add controller function
`setController(Function|Class src)`

Set controller's function that will be created as instance using `new`. If using ES6 - class.
```js
import DirectiveModel from 'valent/directive/directive-model';

class HelloWorldController {
  constructor(params, pipes) {

  }
}
var helloWorldDirective = new DirectiveModel('hello-world');
helloWorldDirective.setController(HelloWorldController)
```


## Set template
`setTemplate(String|Function template)`

Set template for directive. Will throw error if **templateUrl** was set before.

Options:
- template: if type is String - will be set as tempalte content. If type is Function - template content will be result of this function.

```js
import DirectiveModel from 'valent/directive/directive-model';
var helloWorldDirective = new DirectiveModel('hello-world');
helloWorldDirective.setTemplate('<div>...</div>');
```

## Set template url
`setTemplateUrl(String templateUrl)`

Set templateUrl for directive. Will throw error if **template** was set before.

```js
import DirectiveModel from 'valent/directive/directive-model';
var helloWorldDirective = new DirectiveModel('hello-world');
helloWorldDirective.setTemplateUrl('/partials/directives/hello-world.html');
```


## Add directive params
`.setScope(Object params)`
Angular like style to set directive's scope.

https://docs.angularjs.org/api/ng/service/$compile#-scope-

```js
import DirectiveModel from 'valent/directive/directive-model';
var helloWorldDirective = new DirectiveModel('hello-world');
helloWorldDirective.setScope({
  name: '=',
  emptyText: '@',
  done: '&'
});
```

## Dependencies between directives
`.require(String name | Array names)`

If argument type is String
```js
import DirectiveModel from 'valent/directive/directive-model';
var helloWorldDirective = new DirectiveModel('hello-world');

// ng-model - native angular directive
helloWorldDirective.require('ng-model');
```

If argument type is Array
```js
import DirectiveModel from 'valent/directive/directive-model';
var helloWorldDirective = new DirectiveModel('hello-world');

// pane-row - custom directive
helloWorldDirective.require(['ng-model', 'panel-row');
```

To get access to required directives `.require(...controllers)` methods should be implemented at directive controller.

## Directive transclude
`.setTransclude(Boolean)`
Default - `false`

Directive that marks the insertion point for the transcluded DOM of the nearest parent directive that uses transclusion.

https://docs.angularjs.org/api/ng/directive/ngTransclude

```js
import DirectiveModel from 'valent/directive/directive-model';
var helloWorldDirective = new DirectiveModel('hello-world');

// pane-row - custom directive
helloWorldDirective.setTransclude(true);
```

## Set directive restrict
`.setRestrict(String)`
Default - `E`

The restrict option is typically set to:

- 'A' - only matches attribute name
- 'E' - only matches element name
- 'C' - only matches class name

These restrictions can all be combined as needed:
- 'AEC' - matches either attribute or element or class name

NOTE: we dont recomend to use 'C' restrict

```js
import DirectiveModel from 'valent/directive/directive-model';
var helloWorldDirective = new DirectiveModel('hello-world');

helloWorldDirective.setRestrict('A')
```

## Set directive's pipes
`.setPipes(Object)``

Detailed description about directive pipes at separated wiki page.

```js
import DirectiveModel from 'valent/directive/directive-model';
var helloWorldDirective = new DirectiveModel('hello-world');

class TogglePipe() {}
class ListPipe() {}
// pane-row - custom directive
helloWorldDirective.setPipes({
  toggle: TogglePipe,
  items: ListPipe
});
```


## Getters

- getName()
- getControllerName()
- getApplicationName()
- getRequire()
- getTransclude()
- getScope()
- getPipes()
- hasPipes()
- getTemplate()
- getTemplateUrl()

## Add directive model to manager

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
