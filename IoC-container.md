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

## Instantiating beans
A bean definition essentially is a recipe for creating one or more objects. The container looks at the recipe for a named bean when asked, and uses the configuration metadata encapsulated by that bean definition to create (or acquire) an actual object.  

### Instantiation with a constructor
In Bearcat, instantiation with a constructor is quite easy, with JSON-based configuration metadata you can specify your bean class as follows:  
```
{
	"id": "car"
	"func": "car"
}
```

### Instantiation using an instance factory method
To use this mechanism, add the ***factoryBean*** attribute, specify the name of a bean in the current container that containers the instance method that is to be invoked to create the Object. Set the name of the factory method itself with the ***factoryMethod*** attribute.  
```
{
	"id": "car",
	"func": "car",
	"factoryBean": "carFactory",
	"factoryMethod": "createCar"
}
```

carFactory.js
```
var Car = require('./car');

var CarFactory = function() {}

CarFactory.prototype.createCar = function() {
	console.log('CarFactory createCar...');
	return new Car();
}

module.exports = CarFactory;
```

## Dependencies
Dependency injection (DI) is a process whereby objects define their dependencies, that is, the other objects they work with, only through constructor arguments, arguments to a factory method, or properties that are set on the object instance after it is constructed or returned from a factory method. The container then injects those dependencies when it creates the bean. This process is fundamentally the inverse, hence the name Inversion of Control (IoC), of the bean itself controlling the instantiation or location of its dependencies on its own by using direct construction of classes, or the Service Locator pattern.  
Code is cleaner with the DI principle and decoupling is more effective when objects are provided with their dependencies. The object does not look up its dependencies, and does not know the location or class of the dependencies. As such, your classes become easier to test, in particular when the dependencies are on interfaces or abstract base classes, which allow for stub or mock implementations to be used in unit tests.  

DI exists in two major variants, [Constructor-based dependency injection](#constructor-based-dependency-injection) and [Properties-based dependency injection](#properties-based-dependency-injection).  

### Constructor-based dependency injection
Constructor-based DI is accomplished by the container invoking a constructor with a number of arguments, each representing a dependency.  
car.js
```
// the Car has a dependency on an Engine
// a constructor so that the Bearcat container can inject an Engine
var Car = function(engine) {
	this.engine = engine;
}

Car.prototype.run = function() {
	console.log('run car...');
	this.engine.run();
}

module.exports = Car;
```

engine.js
```
var Engine = function() {}

Engine.prototype.run = function() {
	console.log('run engine...');
}

module.exports = Engine;
```

context.json
```
{
	"name": "simple_inject_args",
	"beans": [{
		"id": "car",
		"func": "car",
		"args": [{
			"name": "engine",
			"ref": "engine"
		}]
	}, {
		"id": "engine",
		"func": "engine"
	}]
}
```
in context.json configuration metadata, use the ***args*** attribute to specify the Constructor-based DI. In ***args*** attribute, use the ***name*** attribute to specify the name of the argument, and the ***ref*** attribute to specify the name of the bean in the current container.  

Besides inject a bean into the constructor, you can specify to inject ***value*** or ***var*** into the constructor.  

inject value example:  
car.js  
```
var Car = function(num) {
	this.num = num;
}

Car.prototype.run = function() {
	console.log('run car...');
	return 'car ' + this.num;
}

module.exports = Car;
```

context.json  
```
{
	"name": "simple_args_value",
	"beans": [{
		"id": "car",
		"func": "car",
		"args": [{
			"name": "num",
			"value": 100
		}]
	}]
}
```

main.js
```
var car = bearcat.getBean('car');
car.run(); // car 100
``` 

use the ***value*** attribute to specify the value to be injected into the constructor with the argument named ***num***  

inject var example:  
car.js
```
var Car = function(num) {
	this.num = num;
}

Car.prototype.run = function() {
	console.log('run car...');
	return 'car ' + this.num;
}

module.exports = Car;
```

context.json
```
{
	"name": "simple_args_type",
	"beans": [{
		"id": "car",
		"func": "car",
		"scope": "prototype",
		"args": [{
			"name": "num",
			"type": "Number"
		}]
	}]
}
```

main.js
```
var car = bearcat.getBean('car', 100);
car.run(); // car 100
``` 

use the ***type*** attribute to specify the var type to be injected into the constructor with the argument named ***num***  
type can be ***Object***, ***Number***, ***Array***, ***Boolean***, ***Function***, ***String***  

### Properties-based dependency injection