## Container Overview
Inversion of Control (IoC) is a design pattern that addresses a component's dependency resolution, configuration and lifecycle. IoC is best understood through the Hollywood Principle: "Dont's call us, we'll call you". Bearcat implements IoC with dependency injection (DI). That is components do not look up, they provide plain simple configuration metadata enabling the container to resolve dependencies. The container is wholly responsible for wiring up components, passing resolved objects into JavaScript Object properties or constructors. Bearcat implements the container with basic ***beanFactory*** and high-level ***applicationContext***

## Configuration metadata
Configuration metadata is the key point for developers to tell the Bearcat container to instantiate, configure, and assemble the objects in your application.  
In bearcat, configuration metadata is expressed in JSON style  
The following example shows the basic structure of JSON-based configuration metadata:  
```
{
	id: "...",
	func: "..."
}
```
The ***id*** attribute is a string that you use to indentify the individual bean definition. The ***func*** attribute defines the constructor function for this bean  

## Instantiating a container
Instantiating a Bearcat IoC container is straightforward. Just pass the configuration metadata defined paths to ***bearcat.createApp*** factory function  
```
var Bearcat = require('bearcat');
var configPaths = ['...'];

bearcat.createApp(configPaths);
bearcat.start(function() {
	console.log('bearcat IoC container started');
});
```

## Using the container
When container started, you just use ***getBean*** method to retrieve instances of your beans.  
```
var Bearcat = require('bearcat');
var configPaths = ['...'];

bearcat.createApp(configPaths);
bearcat.start(function() {
	console.log('bearcat IoC container started');
	var dog = bearcat.getBean('dog');
	dog.bite(); // call bite method
});
```

## Bean overview
POJOs managed in Bearcat IoC container are called ***Beans***. These beans are created with the configuration metadata that you supply to the container, in the form of JSON ***beans*** definitions.  
```
{
	"name": "simple",
	"beans": [{
		"id": "...",
		"func": "..."
	}]
}
```