## Overview 
Configuration metadata contains a lot of configuration information, including constructor arguments, property values, and container-specific information such as initialization method, static factory method name, and so on.  

## Configuration Places
In Bearcat, configuration metadata can be written in JSON-style configuration file like context.json for example, or it can be written in the code file with POJOs. The only difference between these two styles is that code-based meta's ***func*** attribute must be ***Function*** specified by the constructor function of the bean, and the configuration-file-based meta's ***func*** attribute is a ***String*** to specify the location of the constructor function.  

code-based meta  
car.js
```
var Car = function() {}

Car.prototype.run = function() {
	console.log('run car...');
	return 'car';
}

// func is the constructor function
module.exports = {
	id: "car",
	func: Car
};
```

configuration-file-based meta  
car.js  
```
var Car = function() {}

Car.prototype.run = function() {
	console.log('run car...');
	return 'car';
}

module.exports = Car;
```

context.json
```
{
	"name": "simple",
	"beans": [{
		"id": "car",
		"func": "car"
	}]
}
```

## Configuration attribute

### Bean attribute
Bean attribute will be wrapped into a [BeanDefinition](https://github.com/bearcatnode/bearcat/blob/master/lib/beans/support/beanDefinition.js) object