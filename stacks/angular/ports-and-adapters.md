# Angular Ports And Adapters

This guide expands the phrase:

```text
Implement Ports and Adapters / Hexagonal Architecture using Angular InjectionToken-based dependency inversion.
```

## Intent

The goal is to keep Angular application code decoupled from replaceable dependencies.

This guidance targets modern standalone Angular. It does not assume Nx, NgRx, or NgModules.

Use a port when the public app or library interface depends on infrastructure, a third-party library, a browser API, an SDK, persistence, analytics, auth, feature flags, logging, time, random IDs, or a remote API.

Do not add ports around services or functions that are internal-only to the library. The boundary is the public interface, not every private implementation detail.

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

## Folder Conventions

Use this shape when the project does not already have a stronger convention:

```text
src/app/
  <feature>/
    application/
      <capability>.port.ts
      <feature>.service.ts
      <feature>.facade.ts
    infrastructure/
      <adapter-name>.adapter.ts
      <capability>.providers.ts
    ui/
      <feature>.component.ts
```

For a library, keep public ports close to the public feature API and keep adapters behind the composition boundary:

```text
projects/<library>/
  src/lib/
    <feature>/
      application/
        <capability>.port.ts
      infrastructure/
        <adapter-name>.adapter.ts
        <capability>.providers.ts
```

Use folders only when they clarify the boundary. For a very small feature, a port and adapter next to the feature code can still be radically simple if the dependency direction is clear.

## Naming Conventions

- Name ports by capability, not by provider: `PaymentsPort`, `ClockPort`, `AnalyticsPort`.
- Name tokens in uppercase with `_PORT`: `PAYMENTS_PORT`, `CLOCK_PORT`, `ANALYTICS_PORT`.
- Name adapters by concrete implementation: `HttpPaymentsAdapter`, `SystemClockAdapter`, `SdkAnalyticsAdapter`.
- Name provider helpers with `provide<Capability>`: `providePayments`, `provideClock`, `provideAnalytics`.
- Name files with the role suffix: `payments.port.ts`, `http-payments.adapter.ts`, `payments.providers.ts`.
- Keep concrete library names out of application-facing interfaces unless the public contract truly exposes that provider.

## Port

```ts
import { InjectionToken } from '@angular/core';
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
import { HttpClient } from '@angular/common/http';
import { Injectable } from '@angular/core';
import { Observable } from 'rxjs';
import { PaymentsPort } from '../application/payments.port';

@Injectable()
export class HttpPaymentsAdapter implements PaymentsPort {
  constructor(private readonly http: HttpClient) {}

  charge(request: ChargeRequest): Observable<ChargeResult> {
    return this.http.post<ChargeResult>('/api/payments/charge', request);
  }
}
```

## Provider

```ts
import { Provider } from '@angular/core';
import { PAYMENTS_PORT } from '../application/payments.port';
import { HttpPaymentsAdapter } from './http-payments.adapter';

export const providePayments = (): Provider[] => [
  { provide: PAYMENTS_PORT, useClass: HttpPaymentsAdapter },
];
```

Register providers through standalone application config, route-level providers, feature provider functions, or component providers. Do not introduce NgModules for this pattern unless the existing project already uses them.

## Testing

```ts
import { TestBed } from '@angular/core/testing';
import { of } from 'rxjs';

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

For component tests, replace the port provider directly:

```ts
const fakePayments: PaymentsPort = {
  charge: () => of({ status: 'approved', transactionId: 'test-transaction' }),
};

await TestBed.configureTestingModule({
  imports: [CheckoutComponent],
  providers: [
    { provide: PAYMENTS_PORT, useValue: fakePayments },
  ],
}).compileComponents();
```

For adapter tests, test translation at the adapter boundary instead of retesting application services:

```ts
it('posts the app-level payment request to the payment API', () => {
  const http = jasmine.createSpyObj<HttpClient>('HttpClient', ['post']);
  http.post.and.returnValue(of({ status: 'approved', transactionId: 'tx-1' }));
  const adapter = new HttpPaymentsAdapter(http);

  adapter.charge({ amountCents: 5000, paymentMethodId: 'pm_123' }).subscribe();

  expect(http.post).toHaveBeenCalledWith('/api/payments/charge', {
    amountCents: 5000,
    paymentMethodId: 'pm_123',
  });
});
```

Testing checks:

- Application tests replace ports with fakes and do not load the real infrastructure dependency.
- Adapter tests verify request/response translation and error handling at the boundary.
- Provider tests are only needed when provider wiring is conditional or non-trivial.
- Do not leave test fakes wired into production providers.

## When Not To Use It

Do not create a port just to wrap:

- A tiny pure function.
- A stable internal helper.
- A dependency that is already local application code.
- A service or function that is private to the library and not part of its public dependency boundary.
- A one-off implementation where the abstraction is harder to understand than the direct call.
- Nx, NgRx, or NgModules unless the project already uses them and the user asks to fit that style.

Use [radically simple](../../phrases/radically-simple.md) to implement this requested architecture with the smallest complete structure. Do not skip ports and adapters when the user asked for them; make the ports meaningful and proportionate to the real boundary.

See [adapter examples](adapter-examples.md) for HTTP, storage, analytics, auth, feature flags, date/time, logging, and third-party SDK boundaries.
