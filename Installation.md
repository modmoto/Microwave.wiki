First install the Microwave nuget package:
```
dotnet add package Microwave
```

Then install the nuget package to choose which persistence you want to use. Right now only mongodb is supported.
```
dotnet add package Microwave.Persistence.MongoDb
```

To register all Microwave dependencies use this in the startup:

```
using Microwave;
using Microwave.Persistence.MongoDb;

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

You should pass a `MicrowaveConfiguration` class to configure microwave by giving Microwave the URIs to
the other services, so it can start discovering the servicenetwork by itself. It will call the services and ask what
events they are providing, so it can start the async handling processes. By passing a "IPersistenceLayer" you tell
microwave which persistence system it has to use. In the constructor of the Persistencelayer you can pass some details
for the used database, such as connectionstring or datbase name.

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
