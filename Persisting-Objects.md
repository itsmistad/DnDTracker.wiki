DnDTracker comes packaged with AWS DynamoDb implementation.

Only `master` and `develop` have their own resources. Pull requests and feature branches do not.

Locally, the app will access your local DynamoDb instance. *Be sure that `start-dynamodb.sh` is running.*

### Retrieving a Persistable Object

All persistable objects derive from `IObject`, usually through `AbstractObject`. This gives every object a `Guid` and `CreateDate`. If you have the guid of your object, you can retrieve it using that:
```C#
var guid = Guid.Parse("a5cdf2f7-ca51-442c-a7f9-8d2e343ce74f");
var persister = Singleton.Get<DynamoDbPersister>();
var result = persister.Get<YourObject>(guid); // <---
```

If, however, you want to retrieve a config key:
```C#
var persister = Singleton.Get<DynamoDbPersister>();
var configKey = persister.Get<ConfigKeyObject>(ConfigKeys.Group.YourConfigKey); // <--
var value = configKey.Value // <--
```

`ConfigKeyObject.Value` is always a `string`. If you are expecting a different Type, you need to parse it natively or using Newtonsoft.Json:
```C#
// ... Example for a bool
if (bool.TryParse(value, out var parsedValue)) // <--
    Log.Debug(parsedValue.ToString());

// ... Example for a JSON object
var yourObject = JsonConvert.DeserializeObject<YourObject>(value);
```

### Retrieving All Persistable Objects by Type

Simple. `Scan<T>()` returns a `List<T>`:
```C#
var persister = Singleton.Get<DynamoDbPersister>();
var results = persister.Scan<YourObject>(); // <--
Log.Debug(results.Count);
```

### Creating a New Persistable Object

Persistable objects usually derive from `AbstractObject`, but at least need to derive from `IObject`.

Here's a simple example, `UserObject`:

```C#
public class UserObject : AbstractObject
{
    [DynamoDBProperty]
    public string Name { get; set; }
    [DynamoDBProperty]
    public DateTime LastLogin { get; set; }

    public UserObject() : base() { } // Required

    public UserObject(string name)
    {
        Name = name;
        LastLogin = DateTime.Now;
    }

    public new void FromDocument(Document document)
    {
        base.FromDocument(document); // Required

        Name = document.TryGetValue("Name", out var entry) ?
            entry.AsString() :
            "";
        LastLogin = document.TryGetValue("LastLogin", out entry) ?
            entry.AsDateTime() :
            DateTime.Now;
    }
}
```

This persistable object has two properties: `Name` and `LastLogin`. Only `Name` is passed through the constructor when the `UserObject` is created.

`FromDocument()` is the method that `DynamoDbPersister` uses when loading items from the table.

Every object **needs** to have a table described in `TableMap`. Otherwise, the persister has nowhere to save or retrieve the object. For our example, we would add this to `TableMap.Load()`:
```C#
private void Load()
{
    Add<ConfigKeyObject>("configkeys");
    Add<LogObject>("logs");
    Add<UserObject>("users"); // <--
}
```

### Saving a Persistable Object

You can save any object by using the instance itself as the parameter:
```C#
var persister = Singleton.Get<DynamoDbPersister>();
persister.Save(new YourObject(/* ... */)); // <--
```