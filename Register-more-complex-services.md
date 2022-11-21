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