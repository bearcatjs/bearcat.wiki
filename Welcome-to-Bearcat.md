Bearcat is a POJOs based application framework which provides a lightweight container for writing simple, maintainable [node.js](http://nodejs.org/). It provides an infrastructural backbone to manage business objects so that developers can focus on application-level business logic. It enables you to build applications from "plain old javaScript object"(POJO) and to apply enterprise services non-invasively to POJOs.  

## Overview of the Bearcat
Bearcat is a combination of a number of parts, every part is loosely coupled to each other, it includes:  

#### Core container  
The Core Container consists of the Core, Beans, Context modules.  

The Core and Beans modules provide the fundamental parts of the framework, including the IoC and Dependency Injection features. The BeanFactory is a sophisticated implementation of the factory pattern. It removes the need for programmatic singletons and allows you to decouple the configuration and specification of dependencies from your actual program logic.  

The Context module builds on the solid base provided by the Core and Beans modules, it inherits its features from the Beans module and resoure loader, applicationContext is its main object.  

#### AOP  
Bearcat provides AOP support based on the core container, it allows you to define, method-interceptors and pointcuts to cleanly decouple code that implements functionality that should be separated.  

## Features
### lightweight container

* Dependency injection implementated Inversion of Control (IoC) to manage POJOs
* AOP based declarative middleware services
* Consistent development and configuration

### Easy

* Simple meta configuration and POJOs
* Lightweight: high development efficiency based on node.js
* Reuseable: POJOs can be used to any development environment
* Invasive: there's no dependence on a container API
* Modular: you just use only those parts that you need
* One stop shop: no need for a dedicated Singleton or factory for every object etc

### Powerful

* Good reference materials: full docs, many examples includes [web todo](https://github.com/bearcatnode/todo), [realtime app](https://github.com/bearcatnode/chatofpomelo-websocket)
* well-tested: test cases [coverage](http://bearcatnode.github.io/bearcat/coverage.html) is over 95%

### Extensible
* Custom features: you can add custom codes to container