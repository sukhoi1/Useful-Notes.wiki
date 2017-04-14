### Moq
> Install-Package Moq

* We cannot mock non-virtual method;
* We can not mock class without an interface dependency;
* New keyword in constructor prevents class with interface dependency from being mocked;

**As a side effect - interface quantity explosion.**