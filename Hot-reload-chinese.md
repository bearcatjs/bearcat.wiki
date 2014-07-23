## 概述
Node.js 代码热更新可以带来很多便利之处, 比如可以在服务不停服的情况下更新代码, 修复一个紧急的bug, 更改代码的逻辑. 尤其是在一个长连接服务上, 比如游戏的前端服务器, 重启总是会造成用户大量的断线以及重连, 用户体验非常不好. 但是默认情况下, Node 是不支持热更新的. 原因主要是因为热更新代码时, 需要保持对老的对象的引用, 这样很容易造成内存泄露.  
Bearcat 提供了一种热更新代码的方式, 当然也是有一定的限制的, 并不是所有的代码更改都可以热更新.  

## 原理
Bearcat 热更新, 基于 Bearcat 底层强大的 IoC 容器, 通过监听特定的事件, 当有文件更新时, 会动态的在bearcat容器内对有代码更新的POJO, 替换其构造函数的prototype里面的方法. 这样, 因为所有的对象都是共享同一个prototype对象的, 因此当动态更新了 prototype 时, 所有的对象都会热更新, 而且对其里面的私有属性不会产生影响.    
这里也就说明了 bearcat 其实热更新的是 ***prototype*** 里面的方法, 当你需要更改对象的私有属性时, 这是不支持的.  

## 监听文件夹
Bearcat 默认会监听应用目录下的 ***hot*** 文件夹里面的内容, 当里面的内容有更新时, bearcat 就会对更新的文件进行热更新  

hot/car.js
```
var Car = function() {

}

Car.prototype.run = function() {
	console.log('run hot car...');
	return 'car hot';
}

module.exports = {
	id: "car",
	func: Car
}
```

由于更新的是 prototype, 因此更新的文件需要提供更新 bean 的 ***id*** 和 ***func***, 来指明需要更新bearcat IoC容器中的哪个bean以及最新的方法定义.  

## $ 注解下代码热更新
如果采用构造函数内 $ 自描述的方式进行配置, 那么就无需 exports 一个 ***id***, ***func*** 的对象, hot 的代码和原来已$注解描述的代码一致, 无需修改  

bus.js
```
var Bus = function() {
	this.$id = "bus";
}

Bus.prototype.run = function() {
	return 'bus';
}

module.exports = Bus;
```

hot/bus.js
```
var Bus = function() {
	this.$id = "bus";
}

Bus.prototype.run = function() {
	return 'bus hot';
}

module.exports = Bus;
```

***注意点***:  
* 改变默认监听的文件夹, 可以通过启动时带上 hpath 目录来进行指定  

```  
node app hpath=xxx  
```

或者

```
node app --hpath=xxx  
```

* 目前版本的bearcat是通过 fs.watch 来进行监听文件夹实现的, 因此只支持监听一级目录的文件改变, 比如当你向 hot 文件夹内更新了一个文件夹时, 这样热更新就会出现问题  

* 热更新时避免使用全局变量(文件内), 相对路径的require, 因为这些都是耦合依赖的

## 例子
* [bearcat hot reload](https://github.com/bearcatnode/bearcat/tree/master/examples/hot_reload)

## 总结
* 松耦合的系统才能很好的进行热更新, Bearcat 通过 IoC 对系统内的对象进行了解偶, 对象间不直接依赖在一起, 对象们通过bearcat变成一个统一完整的整体, 这也使得对系统内部分对象动态更新成为了可能

## 注意
使用 process.env.BEARCAT_HOT = 'off'; 来关闭bearcat热更新功能, 不会对hot reload path进行监控 
