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