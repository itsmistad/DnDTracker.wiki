Because of the nature of the AppState implementation, it is not possible to retrieve the current user's data without a `HttpContextAccessor` instance (accessible from a View) or a `Controller` instance.

It is, however, possible to retrieve a specific user's data through a Condition Expression.

### Retrieving User Data by Property

The following example retrieves a list of users that matches an [AWS Condition Expression](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.OperatorsAndFunctions.html) for `John * EXCEPT John Doe` and logs a debug message of the number of results found.

```C#
var persister = Singleton.Get<DynamoDbPersister>();
var results = persister.Scan<UserObject>(new Expression()
{
    ExpressionStatement = "FirstName = :firstName AND NOT LastName = :lastName",
    ExpressionAttributeValues = new Dictionary<string, DynamoDBEntry>()
    {
        { ":firstName", "John" },
        { ":lastName", "Doe" }
    }
});
Log.Debug($"Found {results.Count} users that matched the expression.");
```

Unfortunately, the `ExpressionAttributeValues` field only supports DynamoDBEntry types. The types your want to query on must either have an implicit operator in `DynamoDBEntry` OR must derive from `DynamoDBEntry` with the proper conversion methods.

### Retrieving User Data by GUID

Instead of scanning the table for the property, you can query the table by key directly:

```C#
var persister = Singleton.Get<DynamoDbPersister>();
var result = persister.Get<UserObject>(Guid.Parse("c6a17a6b-0494-453a-8691-90dcc8bcf1bf"));
if (result != null)
    Log.Debug($"Found the specified user!");
else
    Log.Debug("There is no user with the GUID \"c6a17a6b-0494-453a-8691-90dcc8bcf1bf\".");
```

### Retrieving User Data Through a View

In the following example, example data is pulled from the user's AppState through their current session, and their user data is pulled from the database by their GUID:

```C#
@{
    var session = Singleton.Get<SessionService>();
    var persister = Singleton.Get<DynamoDbPersister>();

    var exampleString = session.Get("ExampleString", "", HttpContextAccessor);
    var exampleFloat = session.Get("ExampleFloat", 0.0f, HttpContextAccessor);
    var exampleJson = session.GetJson("ExampleJson", HttpContextAccessor);
    var guid = session.Get("UserGuid", "", HttpContextAccessor);

    string userFirstName = "stranger";
    if (guid != "") // If the user is logged in...
    {
        var user = persister.Get<UserObject>(Guid.Parse(guid));
        if (user != null) // If the user's data was found in the table...
            userFirstName = user.FirstName;
        else userFirstName = "my dood";
    }
}

<div>
    <p>Well howdy hey, @userFirstName</p>
    <p>@exampleString</p>
    <p>@exampleFloat</p>
    <p>@exampleJson.ToString()</p>
</div>
```

### Retrieving User Data Through a Controller



### Modifying User Data Through a Controller