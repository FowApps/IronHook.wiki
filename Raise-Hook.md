## Usage

### Sample Code

```csharp
/// <summary>
/// Customers Endpoint
/// </summary>
[Route("api/[controller]")]
[ApiController]
public class CustomersController : ControllerBase
{
    private readonly SampleDbContext sampleDbContext;
    private readonly IHookService<IronHookPostgreSqlDbContext> hookService;

    /// <summary>
    /// Ctor
    /// </summary>
    /// <param name="sampleDbContext">
    /// Sample Database Context
    /// </param>
    /// <param name="hookService">
    /// Hook Service
    /// </param>
    public CustomersController(SampleDbContext sampleDbContext, IHookService<IronHookPostgreSqlDbContext> hookService)
    {
        this.sampleDbContext = sampleDbContext;
        this.hookService = hookService;
    }
    /// <summary>
    /// Customer Create
    /// </summary>
    /// <returns></returns>
    [HttpPost(Name = "AddCustomer")]
    [ProducesResponseType(typeof(HookResponse[]),200)]
    public async Task<IActionResult> AddCustomerAsync([FromBody] CustomerRequestDto model)
    {
        var entity = await sampleDbContext.Customers.AddAsync(new Customer
        {
            Name = model.Name,
            Surname = model.Surname,
            Phone = model.Phone
        });
        await sampleDbContext.SaveChangesAsync();
        var response = await hookService.RaiseHookAsync(EventNames.CUSTOMER_CREATED, "1", entity.Entity);
        return Ok(response);
    }
}
```