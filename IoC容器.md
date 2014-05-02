## 容器概览
控制反转(IoC)是一个解决组件间依赖关系，配置和生命周期的设计模式. IoC 因好莱坞的一句名言而被广泛认知: "Dont's call us, we'll call you" (别来叫我,我会来叫你的). Bearcat 用依赖注入(DI)的方式来实现IoC. 依赖注入也就是说,容器内的组件不需要自己去查找,组件只需要提供简单的元数据配置, 使得容器可以根据这些配置来把组件所依赖的注入到组件中去. 依赖注入可以通过构造函数或者对象属性的方式. Bearcat 在底层的***beanFactory***和高层的***applicationContext***中实现IoC容器. 
Inversion of Control (IoC) is a design pattern that addresses a component's dependency resolution, configuration and lifecycle. IoC is best understood through the Hollywood Principle: "Dont's call us, we'll call you". Bearcat implements IoC with dependency injection (DI). That is components do not look up, they provide plain simple configuration metadata enabling the container to resolve dependencies. The container is wholly responsible for wiring up components, passing resolved objects into JavaScript Object properties or constructors. Bearcat implements the container with basic ***beanFactory*** and high-level ***applicationContext***

## Configuration metadata
## 元数据配置
元数据配置是开发者告知Bearcat容器来创建, 配置, 生成应用程序里的对象的关键所在.  
Configuration metadata is the key point for developers to tell the Bearcat container to instantiate, configure, and assemble the objects in your application.  
在Bearcat, 元数据配置以 JSON 的方式来表达  
In bearcat, configuration metadata is expressed in JSON style  
下面的例子演示了基于JSON的元数据配置的基本结构:  
The following example shows the basic structure of JSON-based configuration metadata:  
```
{
	id: "...",
	func: "..."
}
```
***id*** 属性是一个字符串, 用于唯一标识所描述的bean定义. ***func*** 属性定义了该bean所对应的构造函数  
(这里bean指的是Bearcat所管理的对象)  
The ***id*** attribute is a string that you use to indentify the individual bean definition. The ***func*** attribute defines the constructor function for this bean  

## Instantiating a container
## 初始化容器
初始化一个Bearcat IoC 容器非常简单直白. 仅仅是把元数据配置文件的路径作为参数传递给 ***bearcat.createApp*** 这个工厂方法  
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
## 使用容器
当容器启动了, 你可以使用 ***getBean*** 方法来得到bean的实例.  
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
## Bean 概述
在Bearcat IoC 容器中所管理的POJOs也称为 ***Beans***. 这些beans, 容器根据开发者所提供的元数据配置信息来创建, 以JSON ***beans*** 定义的形式  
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
## 实例化 beans
一个bean的定义是创建一个或多个对象的要素. 容器以此来查询创建具体的对象实例.  
A bean definition essentially is a recipe for creating one or more objects. The container looks at the recipe for a named bean when asked, and uses the configuration metadata encapsulated by that bean definition to create (or acquire) an actual object.  

### Instantiation with a constructor
### 通过构造方法来实例化
在Bearcat, 通过构造方法来实例化相当容易, 你可以按照下面基于JSON配置的方式来定义你的bean:  
In Bearcat, instantiation with a constructor is quite easy, with JSON-based configuration metadata you can specify your bean class as follows:  
```
{
	"id": "car"
	"func": "car"
}
```

### Instantiation using an instance factory method
### 通过工厂对象的工厂方法来实例化
通过工厂对象的工厂方法来实例化, 在bean的元数据定义中使用 ***factoryBean*** 属性, 用于指明当前容器中的工厂对象所对应的bean的名字. 通过 ***factoryMethod*** 属性用于指明工厂对象中的方法名作为工厂方法.  
To use this mechanism, add the ***factoryBean*** attribute, specify the name of a bean in the current container and the instance method that is to be invoked to create the Object. Set the name of the factory method itself with the ***factoryMethod*** attribute.  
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
## 依赖关系
依赖注入(DI), 是这样一个过程: 对象定义好自己的依赖关系, 也就是那些所需要依赖的对象, 通过构造函数参数, 工厂方法, 或者是对象创建好后的属性. 然后, 容器根据对象的依赖定义, 把对象所依赖的对象一一注入到对象中去. 这整个过程与一般的处理方式相反, 对象对于依赖并不是主动的去创建, 而是把这一责任交给了容器来完成, 通过容器来完成了控制的反转(IoC), 对象本身不负责依赖的创建工作, 它只是向容器描述清楚自己所需要的依赖, 之后的事情, 就全交给容器来完成了.  
通过DI代码会变得更加清晰明了, 代码之间的耦合也会更加松散. 对象不必要自己去寻找依赖, 把依赖先require进来, 然后实例化, 也就无需要知道依赖所处的位置(require的时候, 数好文件夹有几层, 文件叫什么名字). 
Dependency injection (DI) is a process whereby objects define their dependencies, that is, the other objects they work with, only through constructor arguments, arguments to a factory method, or properties that are set on the object instance after it is constructed or returned from a factory method. The container then injects those dependencies when it creates the bean. This process is fundamentally the inverse, hence the name Inversion of Control (IoC), of the bean itself controlling the instantiation or location of its dependencies on its own by using direct construction of classes, or the Service Locator pattern.  
Code is cleaner with the DI principle and decoupling is more effective when objects are provided with their dependencies. The object does not look up its dependencies, and does not know the location or class of the dependencies. As such, your classes become easier to test, in particular when the dependencies are on interfaces or abstract base classes, which allow for stub or mock implementations to be used in unit tests.  

DI 有两种方式, [基于构造函数的依赖注入](#基于构造函数的依赖注入) 和 [基于对象属性的依赖注入](#基于对象属性的依赖注入)  
DI exists in two major variants, [Constructor-based dependency injection](#constructor-based-dependency-injection) and [Properties-based dependency injection](#properties-based-dependency-injection).  

### Constructor-based dependency injection
### 基于构造函数的依赖注入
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
Properties-based DI is accomplished by the container setting properties dynamicly.  
car.js
```
// the Car has a dependency on an Engine
// in constructor specify the engine properties to null for V8 optimization
var Car = function() {
	this.engine = null;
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
		"props": [{
			"name": "engine",
			"ref": "engine"
		}]
	}, {
		"id": "engine",
		"func": "engine"
	}]
}
```

in context.json configuration metadata, use the ***props*** attribute to specify the Properties-based DI. In ***props*** attribute, use the ***name*** attribute to specify the name of the argument, and the ***ref*** attribute to specify the name of the bean in the current container. 

like the [Constructor-based dependency injection](#constructor-based-dependency-injection), you can also specify to inject ***value*** into the properties.  

inject value example:  
car.js  
```
var Car = function() {
	this.num = null;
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
		"props": [{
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

Note: there is no need for Properties-based dependency injection to inject var type into the properties  

### Lazy-initialized beans  
By default, ApplicationContext implementations eagerly create and configure all singleton beans as part of the initialization process. Generally, this pre-instantiation is desirable, because errors in the configuration or surrounding environment are discovered immediately, as opposed to hours or even days later. When this behavior is not desirable, you can prevent pre-instantiation of a singleton bean by marking the bean definition as lazy-initialized. A lazy-initialized bean tells the IoC container to create a bean instance when it is first requested, rather than at startup.  

In JSON, this behavior is controlled by the ***lazy*** attribute, for example:  
context.json
```
{
	"name": "simple_lazy_init",
	"beans": [{
		"id": "car",
		"func": "car",
		"lazy": true
	}]
}
```

## Bean scopes
When you create a bean definition, you create a recipe for creating actual instances of the class defined by that bean definition. The idea that a bean definition is a recipe is important, because it means that, as with a class, you can create many object instances from a single recipe.  

You can control not only the various dependencies and configuration values that are to be plugged into an object that is created from a particular bean definition, but also the scope of the objects created from a particular bean definition.  

You can use ***scope*** attribute to specify the scope of the bean.  

### The singleton scope
Only one shared instance of a singleton bean is managed, and all requests for beans with an id or ids matching that bean definition result in that one specific bean instance being returned by the Bearcat container. The singleton beans will preInstantiate by default.  

By default, scope is singleton  
```
{
	"name": "simple",
	"beans": [{
		"id": "car",
		"func": "car",
		"scope": "singleton"
	}]
}
```

main.js
```
var car1 = bearcat.getBean('car');
var car2 = bearcat.getBean('car');
// car2 is exactly the same instance as car1
```

### The prototype scope
The non-singleton, prototype scope of bean deployment results in the creation of a new bean instance every time a request for that specific bean is made. That is, the bean is injected into another bean or you request it through a getBean() method call on the container. As a rule, use the prototype scope for all stateful beans and the singleton scope for stateless beans.  

```
{
	"name": "simple",
	"beans": [{
		"id": "car",
		"func": "car",
		"scope": "prototype"
	}]
}
```

main.js
```
var car1 = bearcat.getBean('car');
var car2 = bearcat.getBean('car');
// car2 is not the same instance as car1
```

## Customizing the nature of a bean
### Lifecycle callbacks
To interact with the container's management of the bean lifecycle, you can add ***init*** and ***destroy*** method with the attribute ***init*** and ***destroy***.  

#### Initialization method
car.js
```
var Car = function() {
	this.num = 0;
}

Car.prototype.init = function() {
	console.log('init car...');
	this.num = 1;
	return 'init car';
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
	"name": "simple_init_method",
	"beans": [{
		"id": "car",
		"func": "car",
		"scope": "prototype",
		"init": "init"
	}]
}
```

when car is requested by ***getBean*** invoke, init method will be called to do some init actions  

#### Destruction method
car.js
```
var Car = function() {

}

Car.prototype.destroy = function() {
	console.log('destroy car...');
	return 'destroy car';
}

Car.prototype.run = function() {
	console.log('run car...');
	return 'car';
}

module.exports = Car;
```

context.json
```
{
	"name": "simple_destroy_method",
	"beans": [{
		"id": "car",
		"func": "car",
		"destroy": "destroy"
	}]
}
```

#### Async Initialization method
In Node, almost everything is async, so async initialization is quite common.  
When async initialization is required, use the ***async*** attribute to specify a async initialization method and in the function method, call ***cb*** callback function to end the async init action.  
When multiple async initializations are required, use the ***order*** attribute to specify the order of the bean initialization.  

car.js
```
var Car = function() {
	this.num = 0;
}

Car.prototype.init = function() {
	console.log('init car...');
	this.num = 1;
	return 'init car';
}

Car.prototype.run = function() {
	console.log('run car...');
	return 'car ' + this.num;
}

module.exports = Car;
```

wheel.js
```
var Wheel = function() {}

Wheel.prototype.init = function(cb) {
	console.log('init wheel...');
	setTimeout(function() {
		console.log('asyncInit setTimeout');
		cb();
	}, 1000);
}

Wheel.prototype.run = function() {
	console.log('run wheel...');
	return 'wheel';
}

module.exports = Wheel;
```

contxt.json
```
{
	"name": "simple_async_init",
	"beans": [{
		"id": "car",
		"func": "car",
		"init": "init",
		"order": 2
	}, {
		"id": "wheel",
		"func": "wheel",
		"async": true,
		"init": "init",
		"order": 1
	}]
}
```

in this example, wheel has an async initialization method and must be init before car, so besides set the ***async*** attribute to true, should set the ***order*** attribute to to smaller than the car's.  

## Bean definition inheritance
A bean definition can contain a lot of configuration information, including constructor arguments, property values, and container-specific information such as initialization method, static factory method name, and so on. A child bean definition inherits configuration data from a parent definition. The child definition can override some values, or add others, as needed. Using parent and child bean definitions can save a lot of typing. Effectively, this is a form of templating.  

In Bearcat, use the ***parent*** to specify the parent bean to inherit the bean definition.  

bus.js
```
var Bus = function(engine, wheel, num) {
	this.engine = engine;
	this.wheel = wheel;
	this.num = num;
}

Bus.prototype.run = function() {
	return 'bus ' + this.num;
}

module.exports = {
	func: Bus,
	id: "bus",
	parent: "car",
	args: [{
		name: "engine",
		ref: "engine"
	}, {
		name: "wheel",
		ref: "wheel"
	}]
};
```

car.js
```
var n = 1;

var Car = function(engine, wheel, num) {
	this.engine = engine;
	this.wheel = wheel;
	this.num = num;
	n++;
};

Car.prototype.run = function() {
	this.engine.start();
	this.wheel.run();
	console.log(this.num);
}

module.exports = {
	func: Car,
	id: "car",
	args: [{
		name: "engine",
		ref: "engine"
	}, {
		name: "num",
		value: 100
	}, {
		name: "wheel",
		ref: "wheel"
	}],
	order: 1
};
```

in this example, bus has a parent bean car, and it will inherit the bean definition from car, therefore, bus has the num with value of 100 which is inherited from car.  