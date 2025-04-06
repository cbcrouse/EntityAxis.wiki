EntityAxis includes first-class support for [MediatR](https://github.com/jbogard/MediatR), enabling clean and composable command/query processing using the CQRS pattern.

This guide shows you how to register and use MediatR handlers provided by EntityAxis.

---

## ⚙️ Registering Handlers and Validators

You can register all generic command/query handlers and their validators using the fluent extension method:

```csharp
// Option 1: Use the simplified registration method
services.AddEntityAxisHandlers<ProductCreateModel, ProductUpdateModel, Product, Guid>();

// Option 2: Use the builder pattern for more control
services.AddEntityAxisCommandHandlers<Product, Guid>(builder =>
{
    builder.AddCreate<ProductCreateModel>();
    builder.AddUpdate<ProductUpdateModel>();
    builder.AddDelete();
});

services.AddEntityAxisQueryHandlers<Product, Guid>(builder =>
{
    builder.AddGetById();
    builder.AddGetAll();
    builder.AddGetPaged();
});
```

This will register handlers for:

- `CreateEntityCommand<TModel, TEntity, TKey>`
- `UpdateEntityCommand<TModel, TEntity, TKey>`
- `DeleteEntityCommand<TEntity, TKey>`
- `GetByIdQuery<TEntity, TKey>`
- `GetAllQuery<TEntity, TKey>`
- `GetPagedQuery<TEntity, TKey>`

> 💡 These handlers rely on services like `ICreate`, `IUpdate`, `IDelete`, and `IQueryService`. Make sure they are registered, typically using the `AddEntityAxisCommandService` and `AddEntityAxisQueryService` extensions.

---

## 🔁 Setting Up AutoMapper

EntityAxis uses AutoMapper internally in its handlers to map between your models and domain entities. You must register your mappings during startup.

Example:

```csharp
public class ProductProfile : Profile
{
    public ProductProfile()
    {
        CreateMap<ProductCreateModel, Product>();
        CreateMap<ProductUpdateModel, Product>();
    }
}
```

Then register your profile like this:

```csharp
services.AddAutoMapper(typeof(ProductProfile).Assembly);
```

---

## 🔍 Request Validation

EntityAxis provides validators for its built-in commands and queries using [FluentValidation](https://docs.fluentvalidation.net/).

To enable request validation with MediatR, add this pipeline behavior:

```csharp
services.AddTransient(typeof(IPipelineBehavior<,>), typeof(RequestValidationBehavior<,>));
```

This ensures that commands like `CreateEntityCommand` and `UpdateEntityCommand` are validated before reaching their handlers.

> 📦 The `RequestValidationBehavior<,>` class is included in the [sample app](https://github.com/cbcrouse/EntityAxis/blob/main/samples/SampleApp.Console/MediatR/RequestValidationBehavior.cs), but consumers must define it themselves or reuse a shared version across projects.

---

## ✍️ Custom Create/Update Validators

You can define model-specific validators to ensure your create/update models meet your domain requirements.

Example:

```csharp
public class ProductCreateModelValidator : AbstractValidator<ProductCreateModel>
{
    public ProductCreateModelValidator()
    {
        RuleFor(p => p.Name)
            .NotEmpty().WithMessage("Product name is required.")
            .MaximumLength(100);
    }
}
```

Then register them via:

```csharp
services.AddValidatorsFromAssemblyContaining<ProductCreateModelValidator>();
```

EntityAxis will automatically resolve and invoke these validators when processing commands.

---

## 🚀 Triggering Handlers with IMediator

Once everything is wired up, you can use MediatR like this:

```csharp
// Option 1: Send the generic command directly
var command = new CreateEntityCommand<ProductCreateModel, Product, Guid>(new ProductCreateModel
{
    Name = "Desk",
    Description = "A modern desk"
});

var productId = await mediator.Send(command);

// Option 2: Define a well-named use case class and send that
public class CreateProductCommand
    : CreateEntityCommand<ProductCreateModel, Product, Guid>
{
    public CreateProductCommand(ProductCreateModel model) : base(model) { }
}

// Usage
var customCommand = new CreateProductCommand(new ProductCreateModel
{
    Name = "Chair",
    Description = "An ergonomic chair"
});

var newId = await mediator.Send(customCommand);
```

This sends a `CreateEntityCommand` and returns the ID of the newly created entity.

---

## 📚 See Also

- [Entity Registration](./Entity-Registration)
- [Command & Query Abstractions](./Command-&-Query-Abstractions)
- [Validators and Exceptions](./Validators-and-Exceptions)
- [Testing Strategies](./Testing-Strategies)