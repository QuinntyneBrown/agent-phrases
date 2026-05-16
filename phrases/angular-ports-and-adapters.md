# Angular InjectionToken ports and adapters

## Short Definition

Implement Ports and Adapters / Hexagonal Architecture in Angular using `InjectionToken`-based dependency inversion.

Application code depends on explicit ports. Concrete adapters wrap replaceable libraries, SDKs, browser APIs, persistence, HTTP clients, analytics, auth providers, storage, and other infrastructure.

## Use When

- An Angular feature depends on an external library or infrastructure concern.
- You want application logic to remain testable without real browser APIs, HTTP calls, SDKs, or persistence.
- You expect a dependency may change.
- You want domain or application services to avoid importing concrete third-party APIs directly.

## Agent Meaning

When this phrase is invoked, the agent should:

- Define an application-facing TypeScript interface for the port.
- Export an `InjectionToken<PortInterface>` for that port.
- Inject the token wherever application code needs the capability.
- Implement one or more Angular injectable adapters that satisfy the port.
- Provide the concrete adapter at the composition boundary.
- Use fakes, stubs, or test adapters by replacing the provider in tests.

## Dependency Direction

```text
Application code -> InjectionToken port -> adapter -> library or infrastructure
```

Application code should not import the concrete infrastructure library when a port can represent the dependency.

## Example

```ts
import { Inject, Injectable, InjectionToken } from '@angular/core';
import { Observable } from 'rxjs';

export interface PaymentsPort {
  charge(request: ChargeRequest): Observable<ChargeResult>;
}

export const PAYMENTS_PORT = new InjectionToken<PaymentsPort>('PAYMENTS_PORT');

@Injectable()
export class CheckoutService {
  constructor(@Inject(PAYMENTS_PORT) private readonly payments: PaymentsPort) {}

  submitPayment(request: ChargeRequest): Observable<ChargeResult> {
    return this.payments.charge(request);
  }
}

@Injectable()
export class StripePaymentsAdapter implements PaymentsPort {
  charge(request: ChargeRequest): Observable<ChargeResult> {
    // Wrap Stripe or an API client here.
    throw new Error('Not implemented');
  }
}

export const providePayments = () => [
  { provide: PAYMENTS_PORT, useClass: StripePaymentsAdapter },
];
```

## Not This

This phrase does not mean:

- Add ports for every tiny helper or stable internal function.
- Create empty layers with no replaceability, testing, or boundary value.
- Hide Angular itself from Angular application code.
- Build an abstract factory maze when a token and adapter are enough.
- Make the code less readable to satisfy architecture language.

## Prompt Snippets

```text
For this Angular feature, implement Ports and Adapters / Hexagonal Architecture using Angular InjectionToken-based dependency inversion.
```

```text
Keep the Angular application code decoupled from the SDK. Define a port, inject it through an InjectionToken, and put the SDK calls in an adapter.
```

```text
Review this Angular code for direct infrastructure coupling. Suggest InjectionToken ports where the dependency should be replaceable.
```

## Acceptance Checks

- Application-facing code depends on an interface and `InjectionToken`, not a concrete library.
- The adapter owns all direct calls to the replaceable dependency.
- Providers are configured at a composition boundary.
- Tests can replace the adapter without loading the real dependency.
- The design remains proportionate to the dependency's volatility and importance.

## Pair With

- [radically simple](radically-simple.md) to prevent ports and adapters from becoming ceremonial.
- [Speed is not a goal](speed-is-not-a-goal.md) when refactoring existing Angular code carefully.

