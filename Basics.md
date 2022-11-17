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