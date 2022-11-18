- Create configuration for POCO class. 
- In program.cs
    > Services.Configure<FeaturesConfiguration>(builder.Configuration.GetSection("FeatureName");
- Insert object using
   > IOptions, IOptionsSnapshot, IOptionsMonitor

   > In constructor call it like public IndexModel(*IOptionsSnapshot<FeatureConfiguration>* options)