# NanoRetry

> Sample project. NanoRetry is a fictional C# library created to demonstrate a community-files package. It is not published on NuGet.

A tiny retry-and-backoff helper for .NET. One call, no dependencies.

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![.NET](https://img.shields.io/badge/.NET-8%2B-512BD4.svg)](https://dotnet.microsoft.com/)

## Why

Transient failures (timeouts, 503s) are normal. NanoRetry wraps an operation and retries it with exponential backoff and jitter, so you stop copy-pasting `for` loops.

## Install

```bash
dotnet add package NanoRetry
```

## Quick start

```csharp
using NanoRetry;

var result = await Retry.RunAsync(
    () => httpClient.GetStringAsync(url),
    new RetryOptions { MaxAttempts = 4, BaseDelay = TimeSpan.FromMilliseconds(200) });
```

## Options

| Option | Default | Meaning |
|---|---|---|
| `MaxAttempts` | 3 | Total tries, including the first |
| `BaseDelay` | 200 ms | Delay before the 2nd try; doubles each time |
| `Jitter` | true | Adds random 0-25 % to each delay |
| `ShouldRetry` | any exception | Predicate to decide if an exception is retryable |

## Compatibility

.NET 8 and later. (Illustrative; adjust to your real targets.)

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md) first. Security issues: see [SECURITY.md](SECURITY.md). Everyone is expected to follow the [Code of Conduct](CODE_OF_CONDUCT.md).

## License

MIT. Not sure which license fits your project? See [LICENSE_GUIDE.md](LICENSE_GUIDE.md).
