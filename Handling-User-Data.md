Because of the nature of the AppState implementation, it is not possible to retrieve the current user's data without a `HttpContextAccessor` instance (accessible from a View) or a `Controller` instance.

It is, however, possible to retrieve a specific user's data through a property comparison.

### Accessing User Data by Property

The following example retrieves a list of users that matches an [AWS Condition Expression](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.OperatorsAndFunctions.html) (aka property comparison) and logs a debug message of the number of results found.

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

### Accessing User Data Through a Controller

### Accessing User Data Through a View