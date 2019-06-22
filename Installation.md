First install the Microwave nuget package:
```
dotnet add package Microwave
```

Then install the nuget package to choose which persistence you want to use. Right now only mongodb is supported.
```
dotnet add package Microwave.Persistence.MongoDb.Extensions
```

To register all Microwave dependencies use this in the startup:

```
using Microwave;
using Microwave.Persistence.MongoDb.Extensions;

public void ConfigureServices(IServiceCollection services)
{
    ...
    var config = new MicrowaveConfiguration{
        new Uri("http://localhost:5000"), // this is me
        new Uri("http://localhost:5002")  // this is another service
    }
    
    services.AddMicrowave(config, new MongoDbPersistenceLayer());
}
```

You can pass a `MicrowaveConfiguration` class to configure microwave (such as Databaselocations) and most 
importantly, you have to give Microwave the URIs to the other services, so it can start discovering the 
other services by itself. It will call the services and ask what events they are providing, so it can start the async handling processes.

Also you have to start Microwave with this in the builder section:

```
public void Configure(IApplicationBuilder app)
{
    ...
    app.RunMicrowaveQueries();
}
```

Now you should be able to start the services and the read side will update when something on the write side happens, provided you defined some handlers. Of course you can implement the read side on the write side, too.

The Packages are also available in smaller chunks, like Microwave.Eventstores, Microwave.Domain, etc. if you want them to be used in other projects.

## Database
Microwave uses mongodb as the database and you can define the connectionstring or name in the `MicrowaveConfiguration` classes.

## Microwave UI
To use the microwave UI, install the nuget Package "Microwave.UI" and register it in the startup class.
```
dotnet add package Microwave.UI
```

```
using Microwave;
using Microwave.UI;

public void ConfigureServices(IServiceCollection services)
{
    ...
    services.AddMicrowaveUI();
}

public void Configure(IApplicationBuilder app)
{
    ...
    app.UseMicrowaveUI();
}
```
