## Overview
Node is good at web development, with [Bearcat](https://github.com/bearcatnode/bearcat) Node web development will be easier, faster and more maintainable.  
Let's start our Bearcat in action tutorial series -- web mvc todo  

## Warm up
you can first try out running the todo demo, refer to [todo](https://github.com/bearcatnode/todo)  
![directory structure](images/bearcat-todo.png)
you can add, update, finish, delete your todo lists  

## SQL Schema
this todo is based on mysql, so first of all, we should have our sql schema  
```
DROP TABLE IF EXISTS `bearcat_todo`;
CREATE TABLE `bearcat_todo` (
  `id` bigint(20) NOT NULL,
  `title` varchar(300) default NULL,
  `finished` int(11) default 0,
  `post_date` bigint(20) default 0,
  PRIMARY KEY  (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```

To use [Bearcat-dao](https://github.com/bearcatnode/bearcat-dao) O/R mapping, we should add the following ***IDGenerator*** table to generate the unique id for table ***bearcat_todo***  

```
create table IDGenerator(
    name varchar(50) NOT NULL,
    id bigint(20) unsigned NOT NULL DEFAULT 0,
    
    PRIMARY KEY (name)
)ENGINE=InnoDB DEFAULT CHARSET=utf8;

insert into IDGenerator (name, id) values ('bearcat_todo', 0);
```

## Setup package.json and context.json
add bearcat and bearcat-dao to package.json  

```
"bearcat": "~0.1.0",
"bearcat-dao": "~0.1.0"
```

add context.json, use placeholds to set up configuration corresponding to env  

```
{
	"name": "bearcat-todo",
	"dependencies": {
		"bearcat-dao": "*"
	},
	"scan": "app",
	"beans": [{
		"id": "mysqlConnectionManager",
		"func": "node_modules.bearcat-dao.lib.connection.sql.mysqlConnectionManager",
		"props": [{
			"name": "port",
			"value": "${mysql.port}"
		}, {
			"name": "host",
			"value": "${mysql.host}"
		}, {
			"name": "user",
			"value": "${mysql.user}"
		}, {
			"name": "password",
			"value": "${mysql.password}"
		}, {
			"name": "database",
			"value": "${mysql.database}"
		}]
	}]
}
```

## O/R mapping domain
we now can write our O/R mapping [domain](https://github.com/bearcatnode/bearcat-dao#domain-definition) object, it is a simple POJO, nothing too serious  

```
var TodoDomain = function() {
	this.id = null;
	this.title = null;
	this.finished = 0;
	this.post_date = 0;
}

module.exports = {
	func: TodoDomain,
	primary: [{
		name: "id",
		type: "Long"
	}],
	fields: ["title", "finished", "post_date"],
	tableName: "bearcat_todo"
}
```

## Write todoDao
Then we write todoDao to add CRUDs to table ***bearcat_todo***  
todoDao is a POJO, managed by Bearcat IoC container  

```
var TodoDomain = require('../domain/todoDomain');

var TodoDao = function() {
	this.domainDaoSupport = null;
}

TodoDao.prototype.setDomainDaoSupport = function(domainDaoSupport) {
	this.domainDaoSupport = domainDaoSupport;
}

TodoDao.prototype.getDomainDaoSupport = function() {
	return this.domainDaoSupport;
}

TodoDao.prototype.init = function() {
	// init todoDao with todoDomain to specify the O/R mapping domain for current todoDao
	this.domainDaoSupport.initConfig(TodoDomain);
}

TodoDao.prototype.getList = function(params, cb) {
	var sql = ' 1=1 order by finished asc, id asc limit ?,?';
	return this.domainDaoSupport.getListByWhere(sql, params, null, cb);
}

TodoDao.prototype.addTodo = function(params, cb) {
	var sql = 'insert into ' + this.domainDaoSupport.getTableConfig().getTableName() + ' set title = ?, post_date = ?';
	return this.domainDaoSupport.add(sql, params, cb);
}

TodoDao.prototype.getTodoById = function(id, cb) {
	return this.domainDaoSupport.getById(id, cb);
}

TodoDao.prototype.updateTodo = function(title, id, cb) {
	var sql = 'update ' + this.domainDaoSupport.getTableConfig().getTableName() + ' set title = ? where id = ?';
	return this.domainDaoSupport.update(sql, [title, id], cb);
}

TodoDao.prototype.updateTodoFinished = function(finished, id, cb) {
	var sql = 'update ' + this.domainDaoSupport.getTableConfig().getTableName() + ' set finished = ? where id = ?';
	return this.domainDaoSupport.update(sql, [finished, id], cb);
}

TodoDao.prototype.deleteById = function(id, cb) {
	return this.domainDaoSupport.deleteById(id, cb);
}

module.exports = {
	id: "todoDao",
	func: TodoDao,
	props: [{
		name: "domainDaoSupport",
		ref: "domainDaoSupport"
	}],
	"init": "init"
}
```

## Write todoService
Service is a layer based on Dao, and called by Controller layer  

```
var TodoService = function() {
	this.todoDao = null;
}

TodoService.prototype.getList = function(params, cb) {
	return this.todoDao.getList(params, cb);
}

TodoService.prototype.addTodo = function(params, cb) {
	return this.todoDao.addTodo(params, cb);
}

TodoService.prototype.getTodoById = function(id, cb) {
	return this.todoDao.getTodoById(id, cb);
}

TodoService.prototype.updateTodo = function(title, id, cb) {
	return this.todoDao.updateTodo(title, id, cb);
}

TodoService.prototype.updateTodoFinished = function(finished, id, cb) {
	return this.todoDao.updateTodoFinished(finished, id, cb);
}

TodoService.prototype.deleteById = function(id, cb) {
	return this.todoDao.deleteById(id, cb);
}

module.exports = {
	id: "todoService",
	func: TodoService,
	props: [{
		name: "todoDao",
		ref: "todoDao"
	}]
}
```

## Write todoController
Controller in web is the layer handling request, response  

```
var TodoController = function() {
	this.todoService = null;
}

// get index list
TodoController.prototype.index = function(req, res, next) {
	this.todoService.getList([0, 50], function(err, results) {
		if (err) {
			console.log(err);
			return;
		}
		res.render('index.html', {
			todos: results
		});
	});
}

// create a new todo list
TodoController.prototype.new = function(req, res, next) {
	var title = req.body.title || '';
	title = title.trim();
	if (!title) {
		return res.render('error.html', {
			message: '标题是必须的'
		});
	}
	this.todoService.addTodo([title, Date.now()], function(err, result) {
		if (err) {
			return next(err);
		}
		res.redirect('/');
	})
}

TodoController.prototype.view = function(req, res, next) {
	res.redirect('/');
}

// edit a todo list
TodoController.prototype.edit = function(req, res, next) {
	var id = req.params.id;
	this.todoService.getTodoById(id, function(err, result) {
		if (err) {
			return next(err);
		}

		if (!result) {
			return next();
		}

		result = result[0];
		res.render('todo/edit.html', {
			todo: result
		});
	});
}

// save a todo list
TodoController.prototype.save = function(req, res, next) {
	var id = req.params.id;
	var title = req.body.title || '';
	title = title.trim();
	if (!title) {
		return res.render('error.html', {
			message: '标题是必须的'
		});
	}

	this.todoService.updateTodo(title, id, function(err, result) {
		if (err) {
			return next(err);
		}
		res.redirect('/');
	});
}

// delete a todo list
TodoController.prototype.delete = function(req, res, next) {
	var id = req.params.id;

	this.todoService.deleteById(id, function(err, result) {
		if (err) {
			return next(err);
		}
		res.redirect('/');
	});
}

// finish a todo list
TodoController.prototype.finish = function(req, res, next) {
	var finished = req.query.status === 'yes' ? 1 : 0;
	var id = req.params.id;

	this.todoService.updateTodoFinished(finished, id, function(err, result) {
		if (err) {
			return next(err);
		}
		res.redirect('/');
	});
}

module.exports = {
	id: "todoController",
	func: TodoController,
	props: [{
		name: "todoService",
		ref: "todoService"
	}]
}
```

## Write server.js
start Bearcat, add route to connect, express  
```
var contextPath = require.resolve('./context.json');

var bearcat = Bearcat.createApp([contextPath]);

bearcat.start(function() {
  /**
   * Routing
   */
  var router = urlrouter(function(app) {
    app.get('/', bearcat.getRoute("todoController", "index"));
    app.post('/todo/new', bearcat.getRoute("todoController", "new"));
    app.get('/todo/:id', bearcat.getRoute("todoController", "view"));
    app.get('/todo/:id/edit', bearcat.getRoute("todoController", "edit"));
    app.post('/todo/:id/edit', bearcat.getRoute("todoController", "save"));
    app.get('/todo/:id/delete', bearcat.getRoute("todoController", "delete"));
    app.get('/todo/:id/finish', bearcat.getRoute("todoController", "finish"));
  });
  app.use(router);

  // start app
  app.listen(config.port);
  console.log('Server start on ' + config.port);
});
```

## Just run it

```
node server.js
```

the whole repository is [todo](https://github.com/bearcatnode/todo)