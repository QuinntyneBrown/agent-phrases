---
name: angular-hexagonal-architecture
description: Use when building or reviewing Angular code that should follow Ports and Adapters / Hexagonal Architecture using InjectionToken-based dependency inversion.
---

# Angular Hexagonal Architecture

Use this skill when the user asks for Angular Ports and Adapters, Hexagonal Architecture, dependency inversion, or decoupling from replaceable libraries.

## Dependency Rule

Application code depends on a port. Infrastructure code implements the port.

```text
Angular application code -> InjectionToken port -> adapter -> external dependency
```

## Implementation Pattern

For each meaningful replaceable dependency:

1. Define an application-facing TypeScript interface.
2. Export an `InjectionToken<Interface>`.
3. Inject the token into application services, facades, effects, components, or use cases.
4. Implement an adapter that wraps the concrete dependency.
5. Provide the adapter through Angular DI at a composition boundary.
6. Replace the provider with a fake in tests.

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

## Avoid

- Ports around every tiny helper.
- Empty layers that do not improve testability or replaceability.
- Application code importing the infrastructure library directly after the port exists.
- Complex factories when a simple provider is enough.

## Review Checklist

- Does app-facing code inject an `InjectionToken` instead of importing a concrete dependency?
- Is the adapter the only place that knows about the external API?
- Can tests swap the provider without loading real infrastructure?
- Is the abstraction proportionate to the dependency's volatility and importance?

