# Angular Adapter Examples

These examples show the intended shape for common external dependencies at the public app or library boundary.

They target modern standalone Angular and use `InjectionToken` ports. Keep internal-only services and functions direct.

Shared imports used across examples:

```ts
import { HttpClient } from '@angular/common/http';
import { inject, Injectable, InjectionToken, Provider } from '@angular/core';
import { Observable } from 'rxjs';
```

## HTTP API

```ts
export interface ProductSummary {
  id: string;
  name: string;
}

export interface CatalogPort {
  listProducts(): Observable<ReadonlyArray<ProductSummary>>;
}

export const CATALOG_PORT = new InjectionToken<CatalogPort>('CATALOG_PORT');

@Injectable()
export class HttpCatalogAdapter implements CatalogPort {
  private readonly http = inject(HttpClient);

  listProducts(): Observable<ReadonlyArray<ProductSummary>> {
    return this.http.get<ReadonlyArray<ProductSummary>>('/api/products');
  }
}

export const provideCatalog = (): Provider[] => [
  { provide: CATALOG_PORT, useClass: HttpCatalogAdapter },
];
```

## Browser Storage

```ts
export type ThemePreference = 'light' | 'dark';

export interface PreferencesPort {
  readTheme(): ThemePreference | null;
  saveTheme(theme: ThemePreference): void;
}

export const PREFERENCES_PORT = new InjectionToken<PreferencesPort>('PREFERENCES_PORT');

@Injectable()
export class LocalStoragePreferencesAdapter implements PreferencesPort {
  private readonly key = 'theme';

  readTheme(): ThemePreference | null {
    const value = localStorage.getItem(this.key);
    return value === 'light' || value === 'dark' ? value : null;
  }

  saveTheme(theme: ThemePreference): void {
    localStorage.setItem(this.key, theme);
  }
}

export const providePreferences = (): Provider[] => [
  { provide: PREFERENCES_PORT, useClass: LocalStoragePreferencesAdapter },
];
```

## Analytics

```ts
export interface AnalyticsEvent {
  name: string;
  properties?: Record<string, unknown>;
}

export interface AnalyticsPort {
  track(event: AnalyticsEvent): void;
}

export interface AnalyticsSdk {
  track(name: string, properties?: Record<string, unknown>): void;
}

export const ANALYTICS_PORT = new InjectionToken<AnalyticsPort>('ANALYTICS_PORT');
export const ANALYTICS_SDK = new InjectionToken<AnalyticsSdk>('ANALYTICS_SDK');

@Injectable()
export class SdkAnalyticsAdapter implements AnalyticsPort {
  private readonly sdk = inject(ANALYTICS_SDK);

  track(event: AnalyticsEvent): void {
    this.sdk.track(event.name, event.properties);
  }
}

export const provideAnalytics = (sdk: AnalyticsSdk): Provider[] => [
  { provide: ANALYTICS_SDK, useValue: sdk },
  { provide: ANALYTICS_PORT, useClass: SdkAnalyticsAdapter },
];
```

## Auth

```ts
export interface AuthSession {
  userId: string;
  accessToken: string;
}

export interface AuthPort {
  currentSession(): Promise<AuthSession | null>;
  signIn(email: string, password: string): Promise<AuthSession>;
  signOut(): Promise<void>;
}

export interface AuthSdk {
  getSession(): Promise<AuthSession | null>;
  login(email: string, password: string): Promise<AuthSession>;
  logout(): Promise<void>;
}

export const AUTH_PORT = new InjectionToken<AuthPort>('AUTH_PORT');
export const AUTH_SDK = new InjectionToken<AuthSdk>('AUTH_SDK');

@Injectable()
export class SdkAuthAdapter implements AuthPort {
  private readonly sdk = inject(AUTH_SDK);

  currentSession(): Promise<AuthSession | null> {
    return this.sdk.getSession();
  }

  signIn(email: string, password: string): Promise<AuthSession> {
    return this.sdk.login(email, password);
  }

  signOut(): Promise<void> {
    return this.sdk.logout();
  }
}

export const provideAuth = (sdk: AuthSdk): Provider[] => [
  { provide: AUTH_SDK, useValue: sdk },
  { provide: AUTH_PORT, useClass: SdkAuthAdapter },
];
```

## Feature Flags

```ts
export interface FeatureFlagsPort {
  isEnabled(key: string): boolean;
}

export interface FeatureFlagClient {
  variation(key: string, fallback: boolean): boolean;
}

export const FEATURE_FLAGS_PORT = new InjectionToken<FeatureFlagsPort>('FEATURE_FLAGS_PORT');
export const FEATURE_FLAG_CLIENT = new InjectionToken<FeatureFlagClient>('FEATURE_FLAG_CLIENT');

@Injectable()
export class ClientFeatureFlagsAdapter implements FeatureFlagsPort {
  private readonly client = inject(FEATURE_FLAG_CLIENT);

  isEnabled(key: string): boolean {
    return this.client.variation(key, false);
  }
}

export const provideFeatureFlags = (client: FeatureFlagClient): Provider[] => [
  { provide: FEATURE_FLAG_CLIENT, useValue: client },
  { provide: FEATURE_FLAGS_PORT, useClass: ClientFeatureFlagsAdapter },
];
```

## Date And Time

```ts
export interface ClockPort {
  now(): Date;
  todayIsoDate(): string;
}

export const CLOCK_PORT = new InjectionToken<ClockPort>('CLOCK_PORT');

@Injectable()
export class SystemClockAdapter implements ClockPort {
  now(): Date {
    return new Date();
  }

  todayIsoDate(): string {
    return this.now().toISOString().slice(0, 10);
  }
}

export const provideClock = (): Provider[] => [
  { provide: CLOCK_PORT, useClass: SystemClockAdapter },
];
```

## Logging

```ts
export interface LoggerPort {
  info(message: string, context?: Record<string, unknown>): void;
  error(message: string, error: unknown, context?: Record<string, unknown>): void;
}

export const LOGGER_PORT = new InjectionToken<LoggerPort>('LOGGER_PORT');

@Injectable()
export class ConsoleLoggerAdapter implements LoggerPort {
  info(message: string, context?: Record<string, unknown>): void {
    console.info(message, context ?? {});
  }

  error(message: string, error: unknown, context?: Record<string, unknown>): void {
    console.error(message, error, context ?? {});
  }
}

export const provideLogger = (): Provider[] => [
  { provide: LOGGER_PORT, useClass: ConsoleLoggerAdapter },
];
```

## Third-Party SDK

```ts
export interface PaymentRequest {
  amountCents: number;
  currency: string;
}

export interface PaymentResult {
  transactionId: string;
  status: 'approved' | 'declined';
}

export interface PaymentsPort {
  charge(request: PaymentRequest): Promise<PaymentResult>;
}

export interface PaymentsSdk {
  createCharge(input: { amount: number; currency: string }): Promise<{ id: string; ok: boolean }>;
}

export const PAYMENTS_PORT = new InjectionToken<PaymentsPort>('PAYMENTS_PORT');
export const PAYMENTS_SDK = new InjectionToken<PaymentsSdk>('PAYMENTS_SDK');

@Injectable()
export class SdkPaymentsAdapter implements PaymentsPort {
  private readonly sdk = inject(PAYMENTS_SDK);

  async charge(request: PaymentRequest): Promise<PaymentResult> {
    const result = await this.sdk.createCharge({
      amount: request.amountCents,
      currency: request.currency,
    });

    return {
      transactionId: result.id,
      status: result.ok ? 'approved' : 'declined',
    };
  }
}

export const providePayments = (sdk: PaymentsSdk): Provider[] => [
  { provide: PAYMENTS_SDK, useValue: sdk },
  { provide: PAYMENTS_PORT, useClass: SdkPaymentsAdapter },
];
```
