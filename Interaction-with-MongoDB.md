In each service that works with MongoDB, we should create a new context, that implements IMongoContext.

Here's an example of IMongoContext implementation:
```csharp
internal class MongoContext : IMongoContext
{
    public IMongoDatabase Database { get; private set; }

    public MongoContext(IConfiguration configuration)
    {
        Database = new MongoClient(configuration.GetSection($"{Resources.Connection}:{Resources.MongoSection}:{Resources.MongoConnectionString}").Value)
            .GetDatabase(Resources.MongoCatalog);
    }
}
```

This MongoContext should be then registered as a dependency in Dependency Injector
```csharp
services.AddSingleton<IMongoContext, MongoContext>();
```

And here's an example of MongoContext usage:
```csharp
public class MongoProducts : IMongoDataAccessor<Product>
{
    private readonly IMongoContext _mongoContext;
    private readonly IMapper _mapper;

    /// <summary>
    /// Get Mongo Collection for Products
    /// </summary>
    private IMongoCollection<Product> MongoCollection => _mongoContext.Database.GetCollection<Product>(Resources.Products);

    public MongoProducts(IMongoContext mongoContext, IMapper mapper)
    {
        _mongoContext = mongoContext;
        _mapper = mapper;
    }

    /// <summary>
    /// Asynchronously gets all Products
    /// </summary>
    /// <returns>Task with list of all Products</returns>
    public async Task<IEnumerable<Product>> GetAll()
    {
        var products = await MongoCollection.Find(_ => true).ToListAsync();

        return products;
    }
}
```