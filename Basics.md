# Dependency Inject
## Patterns and Principles
- Inversion of control
- Dependency Inversion Principle

Hard coupling is anti-pattern
- Causing cascading change when we change classes.
- Makes unit testing harder as it's hard to mock the objects.
- Example creating class object in function.

Solutions
- Interface abstraction/create interface.
- Inverting control with construction injection/pass dependencies as parameter.

Inversion of control
- In above scenario, Inversion of control of dependency creation

# Registering a service
- Using top level statement feature and builder pattern
- Order of service registration is not important before build is called.

# Components of DI package
- IServiceCollection -> Register the service.
- IServiceProvider -> Resolves service instance.

# Single Responsibility Principle
- Every module, class or function in a computer program should have a responsibility over a single part of that program. 

# Plain old CLR object (POCO)
- Class without logic. Only with data.

# How to decide to inject the object?
- Does object creation affect testability of the class? Does logical behavior of calls under test changes?
- Do not inject primitive data types.
- We do we call any method of object? if yes then it can be considered as dependency.


# Options Pattern
Use options pattern to pass configuration values.