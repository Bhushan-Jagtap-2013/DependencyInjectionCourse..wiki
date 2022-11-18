> - services.AddTransient<IServiceA, ServiceA>();
> - services.AddSingleton<IserviceB, serviceB>();
> - services.AddScoped<IServices, ServiceC>();


# Transient service
- A new instance every time the service is resolved.
- Each dependent class receives its own unique instance when the dependency is injected by the container. 
- When to use
  - When object contains non thread safe mutable state
  - Small performance cost as multiple objects are created, and garbage collector has more work.
  - Easiest to reason about as new object is created each time.
  - Safest default choice.

# Singlton service
- Once per lifetime of the container / application in case of ASP.net core
- Uses
  - Void unnecessary allocation of objects
  - If object creation is expensive like connection to DB, then good to create it only once.
  - Object should be thread safe.
  - Suitable for stateless functions and caches.
  - Consider memory consumption vs frequency of use.
- Problems
  - Memory leaks if object allocates small amount of memory over large period of time.
  - Avoid single if service is used infrequently.