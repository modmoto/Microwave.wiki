The `EventStore` is your persistance layer that offers saving DomainEvents and restoring Entities by EventSourcing. There is a SnapShot function for performance reasons, if you need it. Inject the `IEventStore` into your desired class and use the functions to save and load entities. The Eventstore uses optimistic concurrency so you have to give him the version of the entity that you are trying to save.

## DomainEvents and Identities

To append DomainEvents to the `EventStore` you have to implement the `IDomainEvent` interface on your DomainEvents. The interface forces you to implement the property `EntityId` so the eventstore can assign the events to the entity. Everything else is up to your choice. The `EventStore` also generates upcounting versions for the DomainEvents. The Identity class is a base class that has two implementations: `StringIdentity` and `GuidIdentity`. You can create them with a string or an guid on the static create method. Equals and == are overwritten so you can use them just like a string or a guid and the eventstore can handle both of them. As Microwave defines Modelbinders and Formatters for those types, they feel like strings/guid regarding the webapi. For more see the chapters below. I found myself using the `StringIdentity` to give an id in a specific scenario more context.

A example immutable implementation could be:


```
public class UserCreatedEvent : IDomainEvent
{
    public UserCreatedEvent(
        GuidIdentity userId,
        string name)
    {
        Name = name;
    }

    public GuidIdentity UserId { get; }
    public Identity EntityId => UserId;
    public string Name { get; }
}

```

## IApply/Entities

To Load an entity the Entity has to implement the Interface `IApply` wich takes a list of DomainEvents and forces you to apply them to your entity. There is a class `Entity` that implements the `IApply` method in a way, so the entity applies the DomainEvent to the Method that has to be implemented with `IApply<T>`. Reflection is used so you might want to do it on your own, if you run into performance issues. Example:

```
public class User : Entity, IApply<UserCreatedEvent>, IApply<UserChangedNameEvent>
{
    public void Apply(UserCreatedEvent domainEvent)
    {
        Id = domainEvent.EntityId;
    }

    private void Apply(UserChangedNameEvent domainEvent)
    {
        Name = domainEvent.Name;
    }

    public Identity Id { get; private set; }
    public string Name { get; private set; }
}

// OR with IApply

public class User : IApply
{
    public void Apply(IEnumerable<IDomainEvent> domainEvents)  // this here is basically what is done in the Entity class with reflection
    {
        foreach (var domainEvent in domainEvents)
        {
            switch (domainEvent)
            {
                case UserCreatedEvent ev: Apply(ev);
                case UserChangedNameEvent ev: Apply(ev);

            }
        }
    }

    public void Apply(UserCreatedEvent domainEvent)
    {
        Id = domainEvent.EntityId;
    }

    public void Apply(UserChangedNameEvent domainEvent)
    {
        Name = domainEvent.Name;
    }

    public Identity Id { get; private set; }
    public string Name { get; private set; }
}
```

## Snapshots

The EventStore supports snapshots that lets you save the state of an entity after a certain times of loading it, so the eventstore does not need to apply too much events at once. The eventstore first loads the snapshot and then applies the remaining events on it. The snapshots only get created when the entity is being loaded, so if you never load the entity, the snapshot is not created on the given threshold. To setup an Entity for Snapshots, just add the Attribute over the class like this:

```
[SnapShotAfter(50)] // entity is being snapshotted after 50 events
public class User : Entity
{
    ...
}
```