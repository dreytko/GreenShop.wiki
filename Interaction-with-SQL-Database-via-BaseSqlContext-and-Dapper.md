BaseSqlContext.cs, created in the Common project, is the basic variant of a context we should use in order to work with a database.
In each service that works with SQL DB, we should create a new context, that inherits BaseSqlContext and implements ISqlContext.

Here's an example of **BaseSqlContext** implementation:
```csharp
internal sealed class SqlContext : BaseSqlContext, ISqlContext
{
    private readonly IConfiguration _configuration;

    public SqlContext(IConfiguration configuration)
    {
        _configuration = configuration;
    }

    /// <summary>
    /// Reads environment variables that store database source and name
    /// </summary>
    public new SqlConnection Context
    {
        get
        {
            var section = _configuration.GetSection($"{Resources.Connection}:{Resources.SqlSection}");
            var dataSource = section.GetSection($"{Resources.DataSource}").Value;
            var initialCatalog = section.GetSection($"{Resources.InitialCatalog}").Value;
            var connectionString = AssembleConnectionString(dataSource, initialCatalog);
            return new SqlConnection(connectionString);
        }
    }
}
```

This SqlContext should be then registered as a dependency in Dependency Injector
```csharp
services.AddSingleton<ISqlContext, SqlContext>();
```

And here's an example of **Dapper** and **SampleSqlContext** usage:
```csharp
public class SqlProducts : ISqlDataAccessor<Product>
{
    private readonly ISqlContext _sql;

    public SqlProducts(ISqlContext sqlContext)
    {
        _sql = sqlContext;
    }

    /// <summary>
    /// Asynchronously gets all Products
    /// </summary>
    /// <returns>Task with list of all Products</returns>
    public async Task<IEnumerable<Product>> GetAll()
    {
        using (var context = _sql.Context)
        {
            var products = await context.GetAllAsync<Product>();

            return products;
        }
    }
}
```