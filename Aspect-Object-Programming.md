## Introduction
Aspect-Oriented Programming (AOP) complements Object-Oriented Programming (OOP) by providing another way of thinking about program structure. The key unit of modularity in OOP is the class, whereas in AOP the unit of modularity is the aspect. Aspects enable the modularization of concerns such as transaction management that cut across multiple types and objects. (Such concerns are often termed crosscutting concerns in AOP literature.)  

## AOP concepts
* Aspect: a modularization of a concern that cuts across multiple classes. Transaction management is a good example of a crosscutting concern in enterprise Node.js applications.  
* Join point: a point during the execution of a program, such as the execution of a method or the handling of an exception.  
* Advice: action taken by an aspect at a particular join point. Different types of advice include "around," "before" and "after" advice.   
* Pointcut: a predicate that matches join points. Advice is associated with a pointcut expression and runs at any join point matched by the pointcut (for example, the execution of a method with a certain name).   
* Target object: object being advised by one or more aspects.  
* AOP proxy: an object created by the AOP framework in order to implement the aspect contracts (advise method executions and so on).  
* Weaving: linking aspects with other application types or objects to create an advised object.  

Types of advice:  
* Before advice: Advice that executes before a join point  
* After returning advice: Advice to be executed after a join point completes normally  
* After throwing advice: Advice to be executed if a method exits by throwing an exception.  
* Around advice: Advice that surrounds a join point such as a method invocation. This is the most powerful kind of advice. Around advice can perform custom behavior before and after the method invocation. It is also responsible for choosing whether to proceed to the join point or to shortcut the advised method execution by returning its own return value or throwing an exception.  

Bearcat supports Before advice, After returning advice and Around advice, since throwing an exception is not a best practise in Node.js  