# HttpPipeline

A fully SOLID, extensible, enterprise‑grade HTTP pipeline for .NET.

This library provides:

- A fluent, ergonomic **HTTP request builder DSL**
- Request validation using **FluentValidation**
- Response validation with:
  - JSON schema validation
  - XML schema validation
  - ProblemDetails parsing
  - Raw fallback
- JSON, XML, FormUrlEncoded, Multipart body helpers
- Authentication helpers (Bearer, Basic)
- Header helpers (Accept, UserAgent, Cookie)
- Query parameter builder
- Timeout helper
- Logging decorator
- DTO binding layer (JSON + XML)
- Unified `Response<T>` wrapper
- Centralized package management via `Directory.Packages.props`

This is a complete foundation for building robust, typed, validated HTTP client SDKs.

---

## 📁 Project Structure

```text
src/
  HttpPipeline.Core/
  HttpPipeline.Schema/
  HttpPipeline.Binding/
  HttpPipeline.Extensions/
  HttpPipeline/
tests/
  HttpPipeline.Core.Tests/
    Builders/
    Validation/
    ContentHandlers/
  HttpPipeline.Schema.Tests/
    Json/
    Xml/
  HttpPipeline.Binding.Tests/
    JsonBinding/
    XmlBinding/
  HttpPipeline.Extensions.Tests/
    DI/
    Helpers/
Directory.Build.props
Directory.Packages.props
HttpPipeline.slnx
README.md
```
---

## 🚀 Features

### 🔧 Fluent Request Builder

```csharp
var request = builder
    // Core Methods
    .WithMethod(HttpMethod.Post)
    .WithUrl("https://api.example.com/users")
    .WithJsonBody(new { Name = "Albert" })
    .WithBearerToken("token123")
    .WithAccept("application/json")
    .WithTimeout(TimeSpan.FromSeconds(10))
    .Build();
    // Convenience Body Methods
    .WithJsonBody<T>(payload)
    .WithXmlBody(XDocument xml)
    .WithFormUrlEncodedBody(IEnumerable<KeyValuePair<string,string>> values)
    .WithMultipartFormDataBody(Action<MultipartFormDataContent> builder)
    // Url Helpers
    .WithQueryParameters(IDictionary<string,string>)
    // Authentication Helpers
    .WithBearerToken(string token)
    .WithBasicAuth(string username, string password)
    // Header Helpers
    .WithAccept(string mediaType)
    .WithUserAgent(string userAgent)
    .WithCookie(string name, string value)
    // Timeout Helper
    .WithTimeout(TimeSpan timeout)
    (applied by the HttpClient decorator)
```

### 🛡 Request Validation

Request options are validated using FluentValidation:

- URL must be absolute
- Method required
- Headers must be non‑empty
- Body optional

### 🛡 Response Validation

Responses are validated using:

- Status code rules
- Required content
- JSON schema validation (optional)
- XML schema validation (optional)
- ProblemDetails parsing
- Raw fallback

### 🔍 Content Handling

The pipeline automatically detects:

- application/problem+json
- application/json
- application/xml
- text/xml
- Heuristic XML (`<root>`)

And produces a unified `ResponseContentResult`.

📐 Schema Validation

- JSON Schema Validation
Uses JsonSchema.Net.
- XML Schema Validation
Uses XSD via `XmlSchemaSet` + `XDocument.Validate()`.

Schemas can be loaded from:

```CSharp
File.OpenRead("Schemas/user-response.xsd")
File.OpenRead("Schemas/order-response.xsd")
```

### 🔄 DTO Binding Layer

Bind JSON or XML responses into typed DTOs.

#### JSON DTO Binding

```CSharp
public record UserDto(string Id, string Name, string Email);

var binder = provider.GetRequiredService<JsonResponseBinder<UserDto>>();
var result = await bindingClient.SendAsync(request, binder);

if (result.IsSuccess)
{
    Console.WriteLine(result.Value!.Name);
}
```

#### XML DTO Binding

```CSharp
public record OrderDto(string OrderId, decimal Total);

var xmlBinder = new XmlResponseBinder<OrderDto>(xml =>
{
    var root = xml.Root!;
    return new OrderDto(
        root.Element("OrderId")!.Value,
        decimal.Parse(root.Element("TotalAmount")!.Value)
    );
});

var result = await bindingClient.SendAsync(request, xmlBinder);
```

### Unified Response Wrapper

```CSharp
public class Response<T>
{
    public T? Value { get; }
    public string RawContent { get; }
    public ProblemDetails? Problem { get; }
    public bool IsSuccess => Problem is null;
}
```

### ResponseBindingHttpClient

This decorator:

1) Sends the request
1) Validates the response
1) Parses JSON/XML
1) Binds DTO
1) Returns `Response<T>`

Usage:

```CSharp
var bindingClient = provider.GetRequiredService<ResponseBindingHttpClient>();
var response = await bindingClient.SendAsync(request, binder);

if (response.IsSuccess)
{
    Console.WriteLine(response.Value);
}
else
{
    Console.WriteLine(response.Problem!.Detail);
}
```

🧩 Logging Decorator
Logs:

- Method
- URL
- Headers
- Body type
- JSON body type
- XML root element
- Query parameter keys
- FormUrlEncoded keys
- Multipart body creation
- Authentication helpers
- Timeout
- Final build

### 🧰 Dependency Injection Setup

```CSharp
services.AddSingleton<IValidator<RequestOptions>, RequestOptionsValidator>();
services.AddSingleton<IValidator<HttpResponseMessage>, HttpResponseMessageValidator>();

services.AddSingleton<IResponseContentHandler>(sp =>
    new CompositeResponseContentHandler(new IResponseContentHandler[]
    {
        new DefaultResponseContentHandler(),
        new XmlResponseContentHandler()
    })
);

services.AddSingleton<IJsonSchemaValidator, JsonSchemaNetValidator>();
services.AddSingleton<IXmlSchemaValidator>(sp =>
{
    var schemas = new[]
    {
        File.OpenRead("Schemas/user-response.xsd"),
        File.OpenRead("Schemas/order-response.xsd")
    };
    return new XsdSchemaValidator(schemas);
});

services.AddSingleton<IResponseValidator, FlexibleResponseValidator>();

services.AddTransient<HttpRequestBuilder>();
services.AddTransient<IHttpRequestBuilder>(sp =>
{
    var core = new HttpRequestBuilder(sp.GetRequiredService<IValidator<RequestOptions>>());
    var logger = sp.GetRequiredService<ILogger<LoggingHttpRequestBuilder>>();
    return new LoggingHttpRequestBuilder(core, logger);
});

services.AddHttpClient<ResponseValidationHttpClient>();
services.AddTransient<ResponseBindingHttpClient>();

services.AddTransient(typeof(JsonResponseBinder<>));
services.AddTransient(typeof(XmlResponseBinder<>));
```

### 🧪 Example End‑to‑End Usage

```CSharp
var builder = provider.GetRequiredService<IHttpRequestBuilder>();

var request = builder
    .WithMethod(HttpMethod.Get)
    .WithUrl("https://api.example.com/user/123")
    .WithBearerToken("token123")
    .WithAccept("application/json")
    .WithTimeout(TimeSpan.FromSeconds(5))
    .Build();

var binder = provider.GetRequiredService<JsonResponseBinder<UserDto>>();
var client = provider.GetRequiredService<ResponseBindingHttpClient>();

var response = await client.SendAsync(request, binder);

if (response.IsSuccess)
{
    Console.WriteLine($"User: {response.Value!.Name}");
}
else
{
    Console.WriteLine($"Error: {response.Problem!.Detail}");
}
```

📜 License
Use freely in your projects.
