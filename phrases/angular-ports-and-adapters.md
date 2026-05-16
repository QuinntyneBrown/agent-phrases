# Angular InjectionToken ports and adapters

## Short Definition

Implement Ports and Adapters / Hexagonal Architecture in Angular using `InjectionToken`-based dependency inversion.

Application code depends on explicit ports. Concrete adapters wrap replaceable libraries, SDKs, browser APIs, persistence, HTTP clients, analytics, auth providers, storage, and other infrastructure.

This phrase targets modern standalone Angular. It does not assume Nx, NgRx, or NgModules.

Scope rule: apply this pattern to external dependencies on the public app or library interface. Do not apply it to internal-only services or functions inside the library.

## Use When

- An Angular feature depends on an external library or infrastructure concern.
- An Angular app or library exposes behavior that depends on an external dependency through its public interface.
- You want application logic to remain testable without real browser APIs, HTTP calls, SDKs, or persistence.
- You expect a dependency may change.
- You want domain or application services to avoid importing concrete third-party APIs directly.

## Agent Meaning

When this phrase is invoked, the agent should:

- Define an application-facing TypeScript interface for the port.
- Export an `InjectionToken<PortInterface>` for that port.
- Inject the token wherever application code needs the capability.
- Implement one or more Angular injectable adapters that satisfy the port.
- Provide the concrete adapter at a standalone composition boundary such as application config, route providers, feature providers, or component providers.
- Use fakes, stubs, or test adapters by replacing the provider in tests.
- Keep internal-only services and functions direct unless they cross the public dependency boundary.

## Dependency Direction

```text
Application code -> InjectionToken port -> adapter -> library or infrastructure
```

Application code should not import the concrete infrastructure library when a port can represent the dependency.

## Example

```ts
import { HttpClient } from '@angular/common/http';
import { Inject, Injectable, InjectionToken, Provider } from '@angular/core';
import { Observable } from 'rxjs';

export interface ChargeRequest {
  amountCents: number;
  paymentMethodId: string;
}

export interface ChargeResult {
  status: 'approved' | 'declined';
  transactionId?: string;
}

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
export class HttpPaymentsAdapter implements PaymentsPort {
  constructor(private readonly http: HttpClient) {}

  charge(request: ChargeRequest): Observable<ChargeResult> {
    return this.http.post<ChargeResult>('/api/payments/charge', request);
  }
}

export const providePayments = (): Provider[] => [
  { provide: PAYMENTS_PORT, useClass: HttpPaymentsAdapter },
];
```

## Not This

This phrase does not mean:

- Add ports for every tiny helper or stable internal function.
- Add ports around private library internals that are not part of the public dependency boundary.
- Create empty layers with no replaceability, testing, or boundary value.
- Hide Angular itself from Angular application code.
- Build an abstract factory maze when a token and adapter are enough.
- Make the code less readable to satisfy architecture language.
- Introduce Nx, NgRx, or NgModule patterns unless the existing project already requires them.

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

## Bad Prompt / Better Prompt

Bad:

```text
Use clean architecture in Angular.
```

Better:

```text
Implement Ports and Adapters / Hexagonal Architecture using Angular InjectionToken-based dependency inversion. Application code should depend on `InjectionToken` ports; adapters should own concrete external library calls.
```

Bad:

```text
Wrap everything in ports.
```

Better:

```text
Use Angular InjectionToken ports for external dependencies on the public app or library interface. Do not add ports around internal-only services or functions.
```

## Acceptance Checks

- Application-facing code depends on an interface and `InjectionToken`, not a concrete library.
- The adapter owns all direct calls to the replaceable dependency.
- Providers are configured at a standalone composition boundary unless the existing project requires otherwise.
- Tests can replace the adapter without loading the real dependency.
- Internal-only library services and functions are not wrapped unnecessarily.
- The design remains proportionate to the dependency's volatility and importance.

## Pair With

- [radically simple](radically-simple.md) to implement the requested ports and adapters pattern with the smallest complete structure.
- [Speed is not a goal](speed-is-not-a-goal.md) when refactoring existing Angular code carefully.

## Related Guides

- [Angular adapter examples](../stacks/angular/adapter-examples.md)
- [Angular folder, naming, and testing conventions](../stacks/angular/ports-and-adapters.md)
