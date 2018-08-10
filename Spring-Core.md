**Inversion of Control**  
   &nbsp;&nbsp;&nbsp;&nbsp;A design principle in which user-written portions of a computer program receive the flow of control from a generic framework. In traditional programming, user written code calls generic library to perform generic tasks. But here control is inverted as generic code is calling the custom written code.  

 **Advantages**
   * Decouples the execution of a task from implementation.
   * Increases modularity of the application
   * Makes testing easier  

**Implementation**
   * Dependency Injection
   * Service Locator  

**Dependency Injection**  
   &nbsp;&nbsp;&nbsp;&nbsp;A technique whereby one object (framework) supplies the dependencies of another object. The client delegates the responsibility of providing its dependencies to external code (injector or framework). The client is not allowed to call the injector code.It is the injecting code that constructs the services and calls the client to inject them. This means the client code does not need to know about the injecting code, how to construct the services or even which actual services it is using; the client only needs to know about the intrinsic interfaces of the services because these define how the client may use the services. This separates the responsibilities of use and construction.   
 **Advantages**  
  * Moves dependency resolution from compile-time to run-time
  * Separation of Concerns
  * Boilerplate Code reduction
  * Configurable components
  * Easy unit testing.  

**Different Forms**
  * Constructor based
  * Setter based
  * Interface based  

**Aspect Oriented Programming**  
 &nbsp;&nbsp;&nbsp;&nbsp;AOP addresses the problem of cross-cutting concerns, which would be any kind of code that is repeated in different methods and can't normally be completely refactored into its own module, like with logging or verification. 

|Terminology| Description|
|-----------|------------------------------------------------------------------------------------------------|  
|**Aspect** |  A modularization of a cross-cutting concern that cuts across multiple classes.|
|**Join point**|A point during the execution of a program, such as the execution of a method or the handling of an exception. In Spring AOP, a join point always represents a method execution.|
|**Advice**|Action taken by an aspect at a particular join point. Different types of advice include "around," "before" and "after" advice. |
|**Pointcut**| A predicate that matches join points. Advice is associated with a pointcut expression and runs at any join point matched by the pointcut  |

**Difference between AspectJ and Spring AOP ?**
* Spring AOP is simpler to use than AspectJ because we don’t need to worry about the weaving process.
* Spring AOP supports AspectJ annotations, so if you are familiar with AspectJ then working with Spring AOP is easier.
* Spring AOP supports only proxy-based AOP, so it can be applied only to method execution join points. AspectJ support all kinds of pointcuts.
* One of the shortcoming of Spring AOP is that it can be applied only to the beans created through Spring Context.  

**What are different ways to configure a Spring Bean?**  
 * XML
 * Annotation
 * Java  

**What are different scopes of Spring Bean?**   

|Scope| Description|
|-----------|------------------------------------------------------------------------------------------------|  
|Singleton| Only one instance of the bean will be created for each container. This is the default scope for the spring beans. While using this scope, make sure spring bean doesn’t have shared instance variables otherwise it might lead to data inconsistency issues because it’s not thread-safe.|
|Prototype| A new instance will be created every time the bean is requested.|
|Request| This is same as prototype scope, however it’s meant to be used for web applications. A new instance of the bean will be created for each HTTP request.|
|Session| A new bean will be created for each HTTP session by the container.|
|Global-session| This is used to create global session beans for Portlet applications.|  

