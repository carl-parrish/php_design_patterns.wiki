#Software Design Principles

##Manifesto for Agile Software Development

We are uncovering better ways of developing
software by doing it and helping others do it.
Through this work we have come to value:

- Individuals and interactions over processes and tools
- Working software over comprehensive documentation
- Customer collaboration over contract negotiation
- Responding to change over following a plan

That is, while there is value in the items on
the right, we value the items on the left more.

## Manifesto for Software Craftsmanship

As aspiring Software Craftsmen we are raising the bar of professional software development by practicing it and helping others learn the craft. Through this work we have come to value:
- Not only working software,
but also well-crafted software
- Not only responding to change,
but also steadily adding value
- Not only individuals and interactions,
but also a community of professionals
- Not only customer collaboration,
but also productive partnerships

That is, in pursuit of the items on the left we have found the items on the right to be indispensable. 



#Application Design Principles

There are five foundation application design principles that have been articulated by Robert "Uncle Bob" Martin as **SOLID** The five princlpals are

* [The Single Responsibility Principle](#srp)
* [The Open Closed Principle](#open_closed)
* [The Liskov Substitution Principle](#liskov)
* [The Interface Segregation Principle](#interface)
* [The Dependency Inversion Principle](#dependency)

Keep in mind that these are _principles_ not laws and so we don't have to have a strict adherence of every design principle to every small class, that said if you're going to break one of these you should be prepared to defend why at a code review. 

All five principles are related if you break one odds are you're breaking some of the others as well. If we maintain all five, our code will be much easier to stay at a quality of craftmanship. 

## The Single Responsiblity Principle

The Single Responsiblity Principle states that a class should have one, and only one reason to change. In other words a class' scope and responsiblity should be narrowly focused and have a cohesive set of available methods, so make sure that all of the methods in a class are aligned with the overall responsibility of that class. 


## The Open Closed Principle

The Open Closed principle states that code is open for extension but closed for modification. 

## The Liskov Substitution Principle

The Liskov Substitution Principle states that you should be able to use any implementation of an abstraction in any place that accepts that abstraction. Or to say it plainer if a class uses an implementation of an interface, it must be able to use **any** implementation of that interface without requiring any modifications. 

```
This principle states that objects should be replaceable with instances of their subtypes without altering the correctness of that program. 

```

## The Interface Segregation Principle

The Interface Segregation principle states that no implementation of an interface should be forced to depend on methods it does not use. 

## The Dependency Inversion Principle

The Dependency Inversion Principle states that high-level code should not depend on low-level code and that abstractions should not depend upon details. 

### Refactoring
In refactoring I’d like to apply the Lean Vision concept of  [5s](http://en.wikipedia.org/wiki/5S_%28methodology%29)

The 5s philosophy was formed in Japan for Lean Manufacturing and are made up of the following:

*(Japanese first then the English translation)*

1. _Seiri_ -> Sort: or knowing where things are — using approaches such as suitable naming  -is crucial, if an Object in a Zend Framework Application is named AuthController it's reasonable to assume its extended from Zend_Auth, like wise if a file is named .htaccess_prod then it should be the .htaccess file used in production.

2. _Seiton_ ->Systematic: There is an old American saying: A place for everything, and everything in its place. A piece of code should be where you expect to find it - and, if not, it should be refactored to get it there.
In Zend Framework (ZF)  Authentication and ACLs are expected to be in the Front Controller Plugin and that plugin is expected to be in /library/

3. _Seiso_ -> Shine:   It’s important to keep the workplace clean in code this is mostly about not littering your code with comments and commented-out code lines that capture history or wishes for the future. Get rid of them. 

4. _Seiketsu_ -> Standardization: Keep a consistent coding style and set of practices within the group 

5. _Shutsuke_ -> Self-discipline: Follow the practices and frequently reflect on one’s work and be willing to change.



### Suggestive Reading. 
* [Code Complete](http://www.amazon.com/Code-Complete-Practical-Handbook-Construction/dp/0735619670/ref=sr_1_1?ie=UTF8&qid=1405968520&sr=8-1&keywords=Code+Complete)
* [Clean Code](http://www.amazon.com/Clean-Code-Handbook-Software-Craftsmanship/dp/0132350882/ref=sr_1_2?ie=UTF8&qid=1405968520&sr=8-2&keywords=Code+Complete)
* [Growing Object-Oriented Software Guided By Tests](http://www.amazon.com/Growing-Object-Oriented-Software-Guided-Tests/dp/0321503627/ref=sr_1_1?s=books&ie=UTF8&qid=1405982890&sr=1-1&keywords=growing+object+oriented+software)
* [The Pragmatic Programmer: From Joruneyman to Master](http://www.amazon.com/The-Pragmatic-Programmer-Journeyman-Master/dp/020161622X/ref=sr_1_4?ie=UTF8&qid=1405968520&sr=8-4&keywords=Code+Complete)
* [The Design of Design](http://www.amazon.com/Design-Essays-Computer-Scientist/dp/0201362988/ref=sr_1_1?s=books&ie=UTF8&qid=1405982992&sr=1-1&keywords=the+design+of+design+essays+from+a+computer+scientist)
* [Domain Driven Design](http://www.amazon.com/Domain-Driven-Design-Tackling-Complexity-Software/dp/0321125215/ref=sr_1_sc_1?s=books&ie=UTF8&qid=1405983103&sr=1-1-spell&keywords=Doman+Driven+Design)
* [Apprenticeship Patterns](http://www.amazon.com/Apprenticeship-Patterns-Guidance-Aspiring-Craftsman/dp/0596518382/ref=sr_1_1?s=books&ie=UTF8&qid=1405983157&sr=1-1&keywords=apprenticeship+patterns) 
* [The Agile Samurai](http://www.amazon.com/Agile-Samurai-Software-Pragmatic-Programmers-ebook/dp/B00AYQNR5K/ref=sr_1_1?s=books&ie=UTF8&qid=1405983288&sr=1-1&keywords=The+Agile+Samurai)
