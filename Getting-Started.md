Welcome to **EntityAxis** — a set of libraries that simplify building clean, modular, and testable applications using CQRS, MediatR, EF Core, and FluentValidation.

This guide walks you through setting up your project to consume the EntityAxis libraries and use them effectively.

---

## 📦 Installation

Install the core libraries via NuGet. These are modular, so you can install only what you need:

```bash
dotnet add package EntityAxis.Abstractions
dotnet add package EntityAxis.MediatR
dotnet add package EntityAxis.MediatR.Registration
dotnet add package EntityAxis.Registration
dotnet add package EntityAxis.EntityFramework
```

> 💡 **Where to install?**  
> If you're following Clean Architecture:
>
> - `EntityAxis.Abstractions` goes in your **Domain** or **Application** project.
> - `EntityAxis.MediatR` belongs in your **Application** project.
> - `EntityAxis.MediatR.Registration`, `EntityAxis.Registration`, and `EntityAxis.EntityFramework` belong in your **Infrastructure** project.

For a deeper explanation of layer boundaries and best practices, see the [Architecture Guide](./Architecture-Guide).

## 🧱 Project Setup

EntityAxis encourages a layered architecture. Here's a typical structure:

- `Domain`: Your core domain entities and interfaces.
- `Application`: Your CQRS commands, queries, and business rules.
- `Infrastructure`: Your data access (EF Core), service implementations, and integration.
- `Presentation`: Web API, Blazor, or Console apps consuming application logic.

EntityAxis packages are designed to slot into the **Application** and **Infrastructure** layers.

## ✍️ Defining Your Entity

Create an entity that implements `IEntityId<TKey>`:

```csharp
public class Product : IEntityId<Guid>
{
    public Guid Id { get; set; }
    public string Name { get; set; } = string.Empty;
}
```

## ✅ Registering Services

You can register all core services using a fluent extension:

```csharp
services.AddEntityAxisCommandService<IProductCommandService, ProductService, Product, Guid>();
services.AddEntityAxisQueryService<IProductQueryService, ProductService, Product, Guid>();
services.AddEntityAxisHandlers<ProductCreateModel, ProductUpdateModel, Product, Guid>();
```

For automatic registration by convention:

```csharp
services.AddEntityAxisCommandAndQueryServicesFromAssembly<ProductService>();
```

This scans for any service implementing `ICommandService<,>` or `IQueryService<,>` and registers all related interfaces.

## 🛠️ Full Sample Configuration

In a console app, your full setup might look like this:

```csharp
var host = Host.CreateDefaultBuilder(args)
    .ConfigureServices((context, services) =>
    {
        // Register in-memory DbContext
        services.AddDbContextFactory<ProductDbContext>(options =>
        {
            options.UseInMemoryDatabase("ProductDb");
        });

        // Register AutoMapper
        services.AddAutoMapper(typeof(ProductProfile).Assembly);

        // Register command/query services
        services.AddEntityAxisCommandAndQueryServicesFromAssembly<ProductCommandService>();

        // Register MediatR handlers and validators
        services.AddMediatR(config => config.RegisterServicesFromAssemblies(AppDomain.CurrentDomain.GetAssemblies()));
        services.AddEntityAxisHandlers<ProductCreateModel, ProductUpdateModel, Product, int>();

        // Register FluentValidation validators and behavior
        services.AddTransient(typeof(IPipelineBehavior<,>), typeof(RequestValidationBehavior<,>));
        services.AddValidatorsFromAssemblyContaining(typeof(ProductUpdateModelValidator));
    })
    .Build();
```

## ⚠️ Version Compatibility Notice

> **Important**: **EntityAxis packages** are tightly versioned and intended to be used together at the same version.

Because each `EntityAxis.*` package may reference shared internal types or interact through generic extensions, it's essential that all packages come from the same release version.

✅ When upgrading one package (e.g., `EntityAxis.EntityFramework`), make sure you upgrade all others (e.g., `EntityAxis.MediatR`, `EntityAxis.Registration`) to the **exact same version**:

```powershell
# Correct
dotnet add package EntityAxis.Abstractions --version 1.2.0
dotnet add package EntityAxis.EntityFramework --version 1.2.0
dotnet add package EntityAxis.MediatR --version 1.2.0
dotnet add package EntityAxis.Registration --version 1.2.0

# Avoid mixing versions
❌ dotnet add package EntityAxis.MediatR --version 1.2.0
❌ dotnet add package EntityAxis.EntityFramework --version 1.1.0
```

This is especially important during preview or pre-release development cycles where APIs may evolve across packages.

---

## 📚 See Also

- [Architecture Guide](./Architecture-Guide) — Philosophy and design structure behind EntityAxis.
- [Command & Query Abstractions](./Command-&-Query-Abstractions) — Understand the building blocks for your services.
- [Entity Registration](./Entity-Registration) — Register services using DI.