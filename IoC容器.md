## 容器概览
控制反转(IoC)是一个解决组件间依赖关系，配置和生命周期的设计模式. IoC 因好莱坞的一句名言而被广泛认知: "Dont's call us, we'll call you" (别来叫我,我会来叫你的). Bearcat 用依赖注入(DI)的方式来实现IoC. 依赖注入也就是说,容器内的组件不需要自己去查找,组件只需要提供简单的元数据配置, 使得容器可以根据这些配置来把组件所依赖的注入到组件中去. 依赖注入可以通过构造函数或者对象属性的方式. Bearcat 在底层的***beanFactory***和高层的***applicationContext***中实现IoC容器. 

## 元数据配置
元数据配置是开发者告知Bearcat容器来创建, 配置, 生成应用程序里的对象的关键所在.  
在Bearcat, 元数据配置以 JSON 的方式来表达  
下面的例子演示了基于JSON的元数据配置的基本结构:  
```
{
	id: "...",
	func: "..."
}
```
***id*** 属性是一个字符串, 用于唯一标识所描述的bean定义. ***func*** 属性定义了该bean所对应的构造函数, func 有两种配置风格, 具体可以参见[bearcat func](https://github.com/bearcatnode/bearcat/wiki/%E9%85%8D%E7%BD%AE%E5%85%83%E6%95%B0%E6%8D%AE%E8%AF%A6%E8%A7%A3#%E9%85%8D%E7%BD%AE%E9%A3%8E%E6%A0%BC)  
(这里bean指的是Bearcat所管理的对象)  

## 初始化容器
初始化一个Bearcat IoC 容器非常简单直白. 仅仅是把元数据配置文件的路径作为参数传递给 ***bearcat.createApp*** 这个工厂方法  
```
var Bearcat = require('bearcat');
var configPaths = ['...'];

bearcat.createApp(configPaths);
bearcat.start(function() {
	console.log('bearcat IoC container started');
});
```

## 使用容器
当容器启动了, 你可以使用 ***getBean*** 方法来得到bean的实例.  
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

## Bean 概述
在Bearcat IoC 容器中所管理的POJOs也称为 ***Beans***. 这些beans, 容器根据开发者所提供的元数据配置信息来创建, 以JSON ***beans*** 定义的形式  
```
{
	"name": "simple",
	"beans": [{
		"id": "...",
		"func": "..."
	}]
}
```

## 实例化 beans
一个bean的定义是创建一个或多个对象的要素. 容器以此来查询创建具体的对象实例.  

### 通过构造方法来实例化
在Bearcat, 通过构造方法来实例化相当容易, 你可以按照下面基于JSON配置的方式来定义你的bean:  
```
{
	"id": "car"
	"func": "car"
}
```

### 通过工厂对象的工厂方法来实例化
通过工厂对象的工厂方法来实例化, 在bean的元数据定义中使用 ***factoryBean*** 属性, 用于指明当前容器中的工厂对象所对应的bean的名字. 通过 ***factoryMethod*** 属性用于指明工厂对象中的方法名作为工厂方法.  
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

## 依赖关系
依赖注入(DI), 是这样一个过程: 对象定义好自己的依赖关系, 也就是那些所需要依赖的对象, 通过构造函数参数, 工厂方法, 或者是对象创建好后的属性. 然后, 容器根据对象的依赖定义, 把对象所依赖的对象一一注入到对象中去. 这整个过程与一般的处理方式相反, 对象对于依赖并不是主动的去创建, 而是把这一责任交给了容器来完成, 通过容器来完成了控制的反转(IoC), 对象本身不负责依赖的创建工作, 它只是向容器描述清楚自己所需要的依赖, 之后的事情, 就全交给容器来完成了.  
通过DI代码会变得更加清晰明了, 代码之间的耦合也会更加松散. 对象不必要自己去寻找依赖, 把依赖先require进来, 然后实例化, 也就无需要知道依赖所处的位置(require的时候, 数好文件夹有几层, 文件叫什么名字). 

DI 有两种方式, [基于构造函数的依赖注入](#基于构造函数的依赖注入) 和 [基于对象属性的依赖注入](#基于对象属性的依赖注入)  

### 基于构造函数的依赖注入
基于构造函数的依赖注入, 容器通过构造函数所表达的依赖关系, 调用构造函数来完成的.  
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
在context.json元数据配置中, 使用 ***args*** 属性来表明这是个基于构造函数的DI. 在 ***args*** 属性里, 使用 ***name*** 属性来指定参数所对应的名字(不影响注入过程, 方便看明白注入关系), ***ref*** 属性来指定当前容器中需要被注入的bean的名字(唯一id).  

除了可以通过构造函数注入另一个bean对象之外, 还可以在构造函数中注入 value(值) 和 var(变量, getBean 调用时可以传入具体参数)  

注入value的例子:  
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

使用 ***value*** 属性来指明需要注入到构造函数里面的变量(变量名是 ***num***)  

注入 var 的例子:  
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

使用 ***type*** 属性来指明需要通过构造函数被注入的名为 ***num*** 的参数  
type 可以是 ***Object***, ***Number***, ***Array***, ***Boolean***, ***Function***, ***String***

### 基于对象属性的依赖注入
基于对象属性的依赖注入是通过容器动态的对对象属性进行设置来完成(这在node.js中非常容易).  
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

在 context.json 元数据配置里, 使用 ***props*** 属性来表面是基于 Properties 的 DI. 同样的, 在 ***props*** 属性里, 使用 ***name*** 来指明 properties 的 name, 使用 ***ref*** 来指明在当前容器中需要注入的bean的名字.  

同 [基于构造函数的依赖注入](#基于构造函数的依赖注入) 一样, 你可以注入 ***value*** 到 properties 中.

注入 value 的例子:  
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

注: 对于基于 Properties 的依赖注入来说, 注入 var 就没什么必要了  

### 懒加载的 beans
默认情况下, ApplicationContext 在启动的时候会积极的创建和配置所有的单例beans. 通常情况下, 预创建是需要的, 因为这样配置或者相关的环境配置可以被及早的发现, 与之相反的则要在几小时或者甚至几天后才能发现. 当这并不是需要的, 你可以阻止 bean 的预创建, 通过标识这个bean定义为懒加载的. 一个懒加载的bean告知IoC容器去创建bean实例当bean被第一次请求(requested)的时候, 而非启动的时候.  

在JSON中, 懒加载可以通过 ***lazy*** 属性, 例如:  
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

## Bean 的 scopes
通过bean的定义, 不仅仅可以定义不同的依赖和配置信息, 还可以定义bean的作用范围(scope).  
可以通过 ***scope*** 属性来定义bean的作用范围  

### 单例 scope
仅仅只有一份单例bean的实例, 所有的对名叫id的bean的请求都返回同一个bean实例. 单例的bean默认会预创建在容器启动的时候.  

默认情况下, 作用范围就是 singleton(单例)  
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

### 多例 scope
多例(prototype)意味着每次对名叫id的bean的请求, 容器都会创建一个新的bean实例. 作为经验, prototype scope 的bean适用于有状态的beans, 而 singleton scope适用于无状态的beans.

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

## 插手一个bean的实例化
### 生命周期回调
添加对容器所管理的bean的生命周期回调, 可以通过使用 ***init*** 和 ***destroy*** 属性来添加 ***init*** 和 ***destroy*** 方法  

#### 初始化init方法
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

当car被 ***getBean*** 调用请求时, init 方法会被调用来做一些初始化的事情.  

#### 析构destroy方法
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

#### 异步init方法
在Node中, 几乎都是异步的, 所以, 异步的init也是相当的普遍.  
当异步init的时候, 使用 ***async*** 属性来标识该init方法是异步的, 并且在init方法里面, 调用 ***cb*** 回调函数来表示异步init方法的结束.  
当有多个异步init方法的时候, 使用 ***order*** 属性来标识bean实例化的顺序, order 越小的越早实例化, 没有order属性的则实例化越晚.  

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

在这个例子中, wheel 有一个异步init方法, 而且必须在 car 之前实例化, 因此除了要设置 ***async*** 属性为true之外, 还需要设置 ***order*** 属性比 car 的 order 的值要小.  

## Bean 定义继承
bean 定义包含很多配置信息, 包含构造函数参数, 对象属性的值, 容器特定属性比如初始化init方法, 工厂方法等等. 一个子bean定义可以继承在父bean定义. 子bean定义可以覆盖一些值, 添加另外一些值. 使用bean定义继承可以节省很多事情, 这其实是模板的一种方式.  

在Bearcat中, 使用 ***parent*** 来指定父bean定义来继承bean定义.  
除了bean定义的继承, 子bean还会继承父bean prototype里面所没有的方法.  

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

在这个例子中, bus 有一个父亲bean car, bus 会继承 car 的 bean 定义, 因此, bus 的 num 的值是100, 这个是从 car 继承而来的.  
## 抽象 bean
当一个bean被标记为是抽象的, 意味着该bean的定义被作为子bean们的模板. 它是抽象的, 不能够被 ***getBean*** 方法调用得到bean实例, 你可以通过 ***bearcat.getFunction*** 方法得到bean的构造函数来处理子bean继承的问题. 类似的, 容器在通过内部 preInstantiateSingletons() 启动的时候也会忽略抽象的bean.  