# ChangeLog

## 0.5.2 (12/16/2026)

### Fixed

- `Content-Language` and the other content headers (such as `Content-Disposition` and `Expires`) are now sent on requests without a body, such as `GET`, when you set them in `RequestOptions.Headers` or the configuration's default request options. They were dropped, because .NET only attaches content headers to a request body.

## 0.5.1 (12/11/2026)

### Security

- On .NET Framework 4.7.2 the SDK now requires `System.Text.Json` 10.0.16 or later (was 10.0.0). 10.0.0 through 10.0.15 have two high-severity denial-of-service vulnerabilities: [CVE-2026-128145](https://github.com/advisories/GHSA-jhxf-6qff-p2jg) and [CVE-2026-136570](https://github.com/advisories/GHSA-mr7c-36pq-2g89). .NET 8, 9 and 10 apps use the runtime's own `System.Text.Json`, so the SDK cannot patch it there: install the .NET runtime update that fixes these CVEs.

## 0.5.0 (11/26/2026)

### Added

- Local mock servers: base URL properties accept plain `http` when the host is a loopback host (`127.0.0.1`, `::1` or `localhost`) that you also add to `AnalyticsAndReportingConfiguration.AllowedHosts`. Before, every base URL had to use HTTPS. Every other host still requires HTTPS. `AnalyticsAndReportingConfiguration.LoopbackHosts` lists the loopback hosts.

### Changed

- Hosts are compared case-insensitively and without IPv6 brackets, so `[::1]` and `::1` match.

## 0.4.0 (11/17/2026)

### Breaking changes

#### Simpler dependency injection

- `AddAnalyticsAndReportingSdk` now registers only the configuration and a singleton `AnalyticsAndReportingClient`. `AnalyticsClient` is no longer registered individually: inject `AnalyticsAndReportingClient` and use its `Analytics` property.
- The SDK no longer uses `IHttpClientFactory` or registers named `HttpClient`s, and no longer depends on `Microsoft.Extensions.Http`. To customise HTTP (proxy, client certificates, test doubles), use the new `AnalyticsAndReportingClient(AnalyticsAndReportingConfiguration, HttpMessageHandler)` constructor.

#### Trusted hosts

- The client constructors throw `InvalidOperationException` when a base URL uses a host that is not trusted (see Security). Add such hosts, for example a proxy, to `AnalyticsAndReportingConfiguration.AllowedHosts`.

### Security

- The access token is sent only to trusted hosts. Before, it was attached to requests for any HTTPS host configured as a base URL.

### Added

- `AnalyticsAndReportingConfiguration.AllowedHosts` for additional hosts trusted with the access token, and `AnalyticsAndReportingConfiguration.DefaultAllowedHosts`. The eBay production hosts and their sandbox counterparts (for example `api.sandbox.ebay.com`) are trusted by default, so the sandbox needs no extra configuration.
- Target framework `net472` (.NET Framework 4.7.2).

### Changed

- Dependency minimums are lowered to the versions Kiota itself requires, so projects can keep older compatible versions: `Microsoft.Kiota.Bundle` >= 1.22.0 and `Microsoft.Extensions.DependencyInjection.Abstractions` >= 6.0.0. Previously the SDK required the newest 10.0.x packages. On .NET Framework the SDK requires `System.Text.Json` >= 10.0.0, matching the oldest supported .NET LTS (.NET 10). None of these minimums has a known vulnerability, and each release is tested at both the minimum and the latest versions.
- On .NET Framework the SDK's HttpClients allow 64 connections per host instead of the `ServicePointManager` default of 2.
- `AnalyticsAndReportingConfiguration.HttpTimeout` and `RequestOptions.Headers` have `set` accessors instead of `init`, so projects compiled with C# 7.3 can assign them. Existing source compiles unchanged; recompile code that was built against 0.3.0.

## 0.3.0 (09/25/2026)

### Added

- Target frameworks `net8.0` and `net9.0`, in addition to `net10.0`.

## 0.2.0 (09/14/2026)

### Breaking changes

#### Renamed clients and members

| Previous | Current |
| --- | --- |
| `AnalyticsRestSubClient` | `AnalyticsClient` |

#### Changed signatures

`AnalyticsClient`:

| Operation | Previous parameters | Current parameters |
| --- | --- | --- |
| `GetTrafficReportAsync` | `(string? dimension, string? filter, string? metric, string? sort, string? accessToken, RequestOptions? requestOptions, CancellationToken cancellationToken)` | `(string dimension, string filter, string metric, string? sort, string? accessToken, RequestOptions? requestOptions, CancellationToken ct)` |
