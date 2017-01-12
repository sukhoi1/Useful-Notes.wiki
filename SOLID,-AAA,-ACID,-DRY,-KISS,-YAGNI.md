## Constructive

## OOP
* Abstraction
* Encapulation
* Inheritance
* Polymorphyzm

## SOLID
* Single Responsibility:
       * Responsibilities: reading data, parsing data, logging, network service, database data modification, business layer logic, etc.;
       * Split a method with multiple responsibilities into smaller methods, but single responsibility;
       * OOP Abstraction;
       * Adapter;
       * Decorator;
       * Composite;
       * Splitting classes into assemblies with correct structure;
       * Strategy;

By the way: "single responsibility" principle contains multiple responsibilities (subprinciples, rules, implementation ways) and can not be applied to itself. It is a guide or a cookbook, but it is not a mathematical definition such as "normalization". The word "responsibility" is not defined as well.

D:
* Dependency Inversion principle - "A class should depend upon Abstractions. Do not depend upon concretions";
* IoC - "Framework calls Application. But not Application calls Framework" (weird, no example);
* Hollywood principle - "don't call us, we'll call you";
* Dependency Injection
* DI Frameworks and IoC Containers are synonyms;
http://stackoverflow.com/questions/6550700/inversion-of-control-vs-dependency-injection
* Service Locator: What's the difference between the Dependency Injection and Service Locator patterns?
http://stackoverflow.com/questions/1557781/whats-the-difference-between-the-dependency-injection-and-service-locator-patte
* DI is more preferable over Service Locator;

[-]
http://stackoverflow.com/questions/56860/what-is-the-liskov-substitution-principle
http://web.archive.org/web/20151128004108/http://www.objectmentor.com/resources/articles/lsp.pdf

## Arrange-Act-Assert (AAA)
Arrange Act Assert.
Test driven development.

## ACID
* Atimicity
* Consistency
* Isolation
* Durability

<img src="https://media.licdn.com/mpr/mpr/AAEAAQAAAAAAAALMAAAAJDJkY2JiZDIyLWMwYzctNDlhYS1hYjc1LThhYTA5MmVhOTM1ZA.jpg" width="400">

## Other:
* DRY;
* KISS;
* YAGNI