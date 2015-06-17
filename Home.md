# Valent

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->


- [Description](#description)
- [Valent components](#valent-components)
- [Valent for angular](#valent-for-angular)
- [Valent angular TODO](#valent-angular-todo)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Description
Valent is the intermediate step between code and frontend framework.

Goal - provide models with agreed interface that could be converted into any other framework. At current version Valent
provide converters for angular.

- In future some components methods could be changed to provide single standard
- This is not a new framework. This is just wrapper for existing
- There are still no released version :)

## Valent components

- Controller
- Directive (web component)
- Route
- Factory (will be removed in near future)

## Valent for angular

Easiest way to develop angular application. Valent removes a lot of cases where you could do wrong:

- There no direct access to $scope. Controller's context is a bridge to angular $scope.
- Templates before adding to angular could be parsed and analyzed. Using $parent, $rootScope or default JS event
handlers in templates is not good experience and Valent could notify about this
- There are no dependencies list. Valent provide Injector component that provide access to angular component. If you need
your own services - just create service class and import in using ES6 / commonJS / AMD featrues.
- There are no unsafe diggest runs. If you need custom diggest run - use Valent provide diggest that run safe diggest.

Features:

- Route and controllers could be configured at one place. Dont need to separate into config and run angular phases.
- Route resolvers could be added globally. For example for checking is user logged in or is user have access ot page.
- Pipe features for directives
- ES6 is welcomed
- $scope properties and methods are presented as class attributes
- Good error notifications if there are wrong angular configs
- There is colored logging all $scope changes if debug mode is on. Debug could be enabled globally or for certain controller.
- Support destructor methods for controllers when $scope is destroyed

## Valent angular TODO
- [ ] Remove factory component. Remove DI from components. That need because I want components to be independent of js framework.
- [ ] Redev Manager. It should not be a singleton
- [ ] Redev Angular converters. Remove static methods?
- [ ] Update components/serializer
- [ ] Add components/url-serializer and components/url-struct to UrlManager
- [ ] Unbind methods and config attributes names form angular concepts 
