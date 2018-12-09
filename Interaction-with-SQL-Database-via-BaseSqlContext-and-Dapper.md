BaseSqlContext.cs, created in the Common project, is the basic variant of a context we should use in order to work with a database.
In each service that works with SQL DB, we should create a new context, that inherits BaseSqlContext.

Here's an example of **BaseSqlContext** implementation:
```csharp
public class SampleSqlContext : BaseSqlContext
{
	// Made for demo purpose only.
	// In real Context, these values should not be hardcoded
	// and JSON should be deserialized into strongly typed object
	private static readonly string connectionStrings = "connectionStrings";
	private static readonly string service = "catalog";
	private static readonly string database = "local";
	private static readonly string dataSource = "dataSource";
	private static readonly string initialCatalog = "initialCatalog";
	private static readonly string _configPath = @"F:\GreenShop\Common\Configuration\config.json";

	/// <summary>
	/// Reads configuration file and returns connection string assembled from it
	/// </summary>
	public new static SqlConnection Context
	{
		get
		{
			using (var file = File.OpenText(_configPath))
			using (var reader = new JsonTextReader(file))
			{
				var json = (JObject)JToken.ReadFrom(reader);
				var db = json[connectionStrings][service][database];
				return new SqlConnection(AssembleConnectionString(db[dataSource].ToString(), db[initialCatalog].ToString()));
			}
		}
	}
}
```

And here's an example of **Dapper** and **SampleSqlContext** usage:
```csharp
public class SampleClass
{
	public List<Product> GetSampleProduct()
	{
		using (var context = SampleSqlContext.Context)
		{
			var products = context.Query<Product>(@"SELECT *
								FROM PRODUCTS").ToList();

			return products;
		}
	}
}
```