Microwave supports distributed systems and you can subscribe to events from any service with just implementing an interface. Microwave will get the events, put them in the handling classes and saves the location where you left of, in case a service is unavailable or an error occurs during the event handling on the client side.

## Subscribing to Domain Events

If you want to react to DomainEvents in your Domain, to trigger other processes, you can do this by implementing the `IHandleAsync` interface in a class. You will have to implement a method that will receive the event as soon as it happens in the Domain. This all happens asynchronouse, so the emitting thread is not blocked by your handling. A handler could look like this:

```
public class WelcomeMailHandler : IHandleAsync<UserCreatedEvent>
{
    private readonly IMailRepository _mailRepository;

    public WelcomeMailHandler(IMailRepository mailRepository)
    {
        _mailRepository = mailRepository;
    }

    public Task HandleAsync(UserCreatedEvent domainEvent)
    {
        await _mailRepository.SendWelcomeMail(domainEvent.UserId);
    }
}
```

Using the `IHandleAsync` is usually useful when updating your write or read model when something happens in another entity that you do not want to reference directly.

## ReadModels and Querries

Microwave has ReadModels and Querries that can be used to create a querry service that is independent from the write 
side and therefore can be run in parallel. There are two main differences between Querries and ReadModels: ReadModels
 can be retrieved with an Identity and Querries are retrieved by their classname. For example you can have a 
 ReadModel that represents a `UserReadModel` that can be retrieved by the UserId and a Querry could be the Top 10 Most
  Active Users in the Domain.

### Querries
To add a Querry, inherit from `Querry` and implement the `IHandle` Interface to register the Querry to the specific 
DomainEvent. A Querry could look like this:

```
public class UserCounterQuerry : Querry, IHandle<UserCreatedEvent>
{
    public int Count { get; private set; }

    public void Handle(UserCreatedEvent domainEvent)
    {
        Count++;
    }
}
```

### Readmodels
To add a ReadModel inherit from `ReadModel` and also implement `IHandle` accordingly. The only difference is that
you have to define when Microwave should create this ReadModel by overriding the `GetsCreatedOn` method. After the 
creation Microwave tracks the ReadModel and updates it when new events emerge. The Readmodel also has a version that
 is being updated alongside with the write side, so you can call the write side with the eventual consistent version.
  If you want to version to be passed in the function, to save it directly in the readmodel or do something else with
   it, implement the `IHandleVersioned` interface and Microwave will also pass the version of the domain event.
  The version is also updated, when the event is not processed by the ReadModel. For example the entity could create 
  another event `UserDeletedEvent` but as there is no `IHandle` implemented, the event get skipped but the version 
  will still be updated. 
  A ReadModel could look like this:

```
public class UserReadModel : ReadModel, IHandle<UserCreatedEvent>, IHandleVersioned<UserChangedNameEvent>
{
    public void Handle(UserCreatedEvent domainEvent)
    {
        Id = domainEvent.EntityId;
    }

    public void Apply(UserChangedNameEvent domainEvent, long version)
    {
        Name = domainEvent.Name;
        InnerVersion = version;
    }

    public Identity Id { get; private set; }
    public string Name { get; private set; }
    public long InnerVersion { get; private set; }
    
    public override Type GetsCreatedOn => typeof(UserCreatedEvent);
}
```

### Loading Querries and Readmodels
To load the Querries and ReadModels there are two Repositories `IQuerryRepository` and `IReadModelRepository` that offer functionality to load and update Querries/Readmodels. You can use them to update Querries or Readmodels inside a IHandleAsync by yourself, if you need to.


The Locations are optional, if they are not provided, Microwave will try to get the events from the `DefaultDomainEventLocation`, wich is the uri provided in the constructor.