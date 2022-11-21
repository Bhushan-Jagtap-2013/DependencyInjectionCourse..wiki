# Service Descriptors
- Services descriptors contains information about registered services.
- Provided by IServiceCollection and IServiceProvider.
- Includes information about type of service, implementation of service, life time.
- Service descriptors creation
   > new ServiceDescriptor()

   > ServiceDescriptor.Describe()

   > ServiceDescriptor.Singleton

# Add vs tryAdd
- If there are multiple add for same service then last one wins.
- TryAdd will not add service if it's already registered.
- Note: Both the old and new registered objects will remain the IServiceCollections in service object.

# Services.Replace Services.RemoveAll
- To replace and remove the service with new implementation.

# Access multiple implementations of service
- If we directly access multiple implementations then we only get last registered service.
- To access all use IEnumerable< Type > during constructor injection.
- Use this pattern to add more and more rule to test against. Each rule will be a separate service.

# Problem with multiple implementations with add
- This will allow multiple of same implementations to be registered.
- Use TryAddEnumerable() to avoid same implementation to be added twice.

# Implementation factory
- Provides complete control over creation of implementation type.
- Provide Func delegate to control the process.
- Forwarding Registration

# Class with two interfaces
 - If we try to create instance of tow interfaces, two different objects will be created.
 - To Solve this, create object manually and pass it during instance creation at dependency injection time.
  > var greetingService = new GreetingService(builder.Environment);
  > services.TryAddSingleton<IHomePaggeGreetingService>(greetingService);
  > services.TryAddSingleton<ILoggedInUserGreetingSErvice(greeingService);