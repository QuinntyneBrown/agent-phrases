# Angular Ports And Adapters

This guide expands the phrase:

```text
Implement Ports and Adapters / Hexagonal Architecture using Angular InjectionToken-based dependency inversion.
```

## Intent

The goal is to keep Angular application code decoupled from replaceable dependencies.

Use a port when application code needs a capability and the concrete provider is infrastructure, a third-party library, a browser API, an SDK, persistence, analytics, auth, feature flags, logging, time, random IDs, or a remote API.

## Recommended Shape

```text
src/app/
  checkout/
    application/
      checkout.service.ts
      payments.port.ts
    infrastructure/
      stripe-payments.adapter.ts
      payments.providers.ts
```

The exact folders can vary. The important part is the dependency direction:

```text
application -> port token -> adapter -> infrastructure
```

## Port

```ts
import { InjectionToken } from '@angular/core';
import { Observable } from 'rxjs';

export interface PaymentsPort {
  charge(request: ChargeRequest): Observable<ChargeResult>;
}

export const PAYMENTS_PORT = new InjectionToken<PaymentsPort>('PAYMENTS_PORT');
```

## Application Service

```ts
import { Inject, Injectable } from '@angular/core';
import { Observable } from 'rxjs';
import { PAYMENTS_PORT, PaymentsPort } from './payments.port';

@Injectable()
export class CheckoutService {
  constructor(@Inject(PAYMENTS_PORT) private readonly payments: PaymentsPort) {}

  charge(request: ChargeRequest): Observable<ChargeResult> {
    return this.payments.charge(request);
  }
}
```

## Adapter

```ts
import { Injectable } from '@angular/core';
import { Observable } from 'rxjs';
import { PaymentsPort } from '../application/payments.port';

@Injectable()
export class StripePaymentsAdapter implements PaymentsPort {
  charge(request: ChargeRequest): Observable<ChargeResult> {
    // Translate app-level request into the concrete library or API call.
    throw new Error('Not implemented');
  }
}
```

## Provider

```ts
import { Provider } from '@angular/core';
import { PAYMENTS_PORT } from '../application/payments.port';
import { StripePaymentsAdapter } from './stripe-payments.adapter';

export const providePayments = (): Provider[] => [
  { provide: PAYMENTS_PORT, useClass: StripePaymentsAdapter },
];
```

## Testing

```ts
const fakePayments: PaymentsPort = {
  charge: () => of({ status: 'approved' }),
};

TestBed.configureTestingModule({
  providers: [
    CheckoutService,
    { provide: PAYMENTS_PORT, useValue: fakePayments },
  ],
});
```

## When Not To Use It

Do not create a port just to wrap:

- A tiny pure function.
- A stable internal helper.
- A dependency that is already local application code.
- A one-off implementation where the abstraction is harder to understand than the direct call.

Use [radically simple](../phrases/radically-simple.md) as the counterweight: add a port when the boundary is real.

