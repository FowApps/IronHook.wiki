## Usage

### Dotnet 5

Initalize `Startup` configuration.

```csharp
services.AddIronHook(options =>
{
    options.UseNpgsql(Configuration.GetConnectionString("Default"), opts => opts.UseIronHookNpgsqlMigrations());
});
```

after

```csharp
public void Configure(IApplicationBuilder app, IWebHostEnvironment env)
{
   app.MigrateIronHook();
  // ...
}
```

<hr/>

### Dotnet 6

Initalize `Program` configuration.

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddIronHook(opts =>
{
    opts.UseNpgsql(
        builder.Configuration.GetConnectionString("Default"),
        opts =>opts.UseIronHookNpgsqlMigrations()
        );
});

var app = builder.Build();

app.MigrateIronHook();
```

Now you can start hook operations.

[Next Page](https://github.com/FowApps/IronHook/wiki/Define-Hook)