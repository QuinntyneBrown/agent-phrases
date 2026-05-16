---
name: angular-hexagonal-architecture
description: Use when building or reviewing Angular code that should follow Ports and Adapters / Hexagonal Architecture using InjectionToken-based dependency inversion.
---

# Angular Hexagonal Architecture

Use this skill when the user asks for Angular Ports and Adapters, Hexagonal Architecture, dependency inversion, or decoupling from replaceable libraries.

Assume modern standalone Angular. Do not introduce Nx, NgRx, or NgModules unless the existing project already requires them.

Apply this pattern to external dependencies on the public app or library interface. Do not wrap internal-only services or functions just to satisfy the pattern.

## Dependency Rule

Application code depends on a port. Infrastructure code implements the port.

```text
Angular application code -> InjectionToken port -> adapter -> external dependency
```

## Implementation Pattern

For each external dependency on the public app or library interface:

1. Define an application-facing TypeScript interface.
2. Export an `InjectionToken<Interface>`.
3. Inject the token into application services, facades, effects, components, or use cases.
4. Implement an adapter that wraps the concrete dependency.
5. Provide the adapter through standalone Angular DI at a composition boundary such as app config, route providers, feature providers, or component providers.
6. Replace the provider with a fake in tests.

Use capability-based names: `PaymentsPort`, `PAYMENTS_PORT`, `HttpPaymentsAdapter`, and `providePayments`. Prefer files named `payments.port.ts`, `http-payments.adapter.ts`, and `payments.providers.ts` when the project has no stronger convention.

## Good Candidates For Ports

- Remote APIs.
- Browser storage.
- Auth providers.
- Analytics.
- Feature flags.
- Payment SDKs.
- Date/time providers.
- ID generation.
- Logging.
- Third-party UI or data SDKs when the app should not depend on them directly.

Common adapter examples include HTTP API adapters, local storage adapters, analytics SDK adapters, auth SDK adapters, feature flag client adapters, system clock adapters, logger adapters, and third-party SDK adapters.

## Avoid

- Ports around every tiny helper.
- Ports around internal-only services or functions.
- Empty layers that do not improve testability or replaceability.
- Application code importing the infrastructure library directly after the port exists.
- Complex factories when a simple provider is enough.
- Nx, NgRx, or NgModule patterns unless the project already uses them.

## Review Checklist

- Does app-facing code inject an `InjectionToken` instead of importing a concrete dependency?
- Is the adapter the only place that knows about the external API?
- Can tests swap the provider without loading real infrastructure?
- Are fakes used only in tests, not production providers?
- Is the abstraction proportionate to the dependency's volatility and importance?
