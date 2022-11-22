# Service Resolution Mechanisms
- IServiceProvider
- ActivatorUtilities - Create object that are not registered directly into DI container. Create objects using its constructor.

# DI constructor rules
- Assign default values for arguments not provided by the container
- When services are resolved, a public constructor is required
- Only single application constructor can exist for services resolved via ActivationUtilities (Framework components such as controllers)

# Injecting the dependencies into controllers
- ASP.NET Core activates/creates a new controller instance per request
- Instead of constructor, pass the field into function. Mark the parameter as [ FromServices ]. This will cause object to be created whenever function is created instead of at parent class constructor time.

# Action Injection
- Inject object in function instead of constructor.
- Action injection may be more efficient if a dependency is only needed by a single action.
- If there are lot of action, controller might have to many responsibilities and can be divided into more focused constructors.

# Minimum APIs
# Injecting services into middleware
- Middle ware should contain RequestDelegate next parameter in constructor.
- To create object, use app.UseMiddleWare<LastRequestMiddleware>
- Middleware object are singleton and will be present for entire lifetime of application.
- **For per request scope, use Invoke\InvokeAsyc instead of constructor.**

# Factory based middleware
-
