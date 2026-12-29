# VSTHRD200 Use `Async` suffix for async methods

The .NET Guidelines for async methods includes that such methods
should have names that include an "Async" suffix.

Methods that return awaitable types such as `Task` or `ValueTask`
should have an Async suffix.
Methods that do not return awaitable types should not use the Async suffix.
Operators and other methods whose names cannot be chosen are excluded.

Custom async-focused return types can be configured to require the suffix.
See the [configuration](configuration.md#types-that-require-the-async-suffix) topic.

## Configure which methods require the suffix

By default, VSTHRD200 requires the suffix at all access levels.
For example, to exempt private methods and local functions, add this to `.editorconfig`:

```editorconfig
[*.{cs,vb}]
dotnet_code_quality.VSTHRD200.api_surface = public, internal
```

Choose one or more comma-separated groups based on the effective visibility of the method and its containing types:

- `public` includes public, protected and protected internal methods.
- `internal` (or `friend`) includes internal and private protected methods.
- `private` includes private methods and local functions.

Use `all` for the default behavior or `none` to stop requiring the suffix.
Unrecognized values fall back to `all`.
The warning about using the suffix on a non-awaitable method is unaffected.

## Examples of patterns that are flagged by this analyzer

This `Task`-returning method should have a name that ends with Async:

```csharp
async Task DoSomething() // analyzer flags this line
{
    await Task.Yield();
}
```

This method should not have a name that ends with Async, since it does not return an awaitable type:

```csharp
bool DoSomethingElseAsync() // analyzer flags this line
{
    return false;
}
```

## Solution

Simply rename the method to end in "Async" (or remove the suffix, as appropriate):

```csharp
async Task DoSomethingAsync()
{
    await Task.Yield();
}

bool DoSomethingElse()
{
    return false;
}
```


A code fix exists to automatically rename such methods.
