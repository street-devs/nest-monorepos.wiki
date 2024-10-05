The `BaseNestAppModule` is a customizable and modular utility for integrating advanced logging, request tracing, and API response transformations into your NestJS application. This module leverages the powerful logging capabilities of `nestjs-pino` and includes a set of interceptors and services designed to enhance observability, structured logging, and monitoring.

## Key Features

- Advanced Logging: Configurable logging powered by `nestjs-pino` with support for pretty logs, custom response time attributes, and request/response auto-logging.
- Request Tracing: Optional integration with a tracing interceptor to track the lifecycle of HTTP requests.
- API Response Transformation: Option to transform and structure API responses with status details.
- Global Setup: Once initialized, it automatically applies globally across the entire application.

## How to Use

### Import the Module

You can import BaseNestAppModule into your main application module (or any other module) by calling the forRoot method.

```typescript
import { Module } from '@nestjs/common';
import { BaseNestAppModule } from '@lib/nest-app';

@Module({
  imports: [
    BaseNestAppModule.forRoot({
      autoLoggingRequestResult: true,
      requestTracing: true,
      transformReponse: true,
    }),
  ],
})
export class AppModule {}
```

2. Configuration Options

The forRoot method accepts a configuration object of type `IMonitoringModuleDefinitions`:

| Parameter                | Type                 | Default         | Description                                                                                 |
|--------------------------|----------------------|-----------------|---------------------------------------------------------------------------------------------|
| excludedRoutes           | `RouteInfo[]`        | `/health` route | Defines the routes to exclude from logging.                                                 |
| level                    | `LogLevel`           | -               | Sets the logging level (debug, error, warn, etc.).                                          |
| autoLoggingRequestResult | `boolean`            | false           | Enables or disables automatic logging of request results.                                   |
| pinoHttp                 | `Params['pinoHttp']` | -               | Custom configuration for Pino HTTP logging.                                                 |
| requestTracing           | `boolean`            | false           | Enables request tracing, logging unique request identifiers and tracking request lifecycle. |
| transformReponse         | `boolean`            | false           | Enables response transformation, which structures responses and includes status details.    |

#### Example Configuration

```typescript
BaseNestAppModule.forRoot({
  excludedRoutes: [
    {
      method: RequestMethod.GET,
      path: '/login',
    },
  ],
  autoLoggingRequestResult: true,
  pinoHttp: {
    customAttributeKeys: { responseTime: 'durationMs' },
  },
  requestTracing: true,
  transformReponse: true,
});
```

## Services Provided

- `LoggerService`: Main service used for logging throughout the application.
- `LoggerRequestService`: Handles logging at the request level.
- `LoggerGlobalService`: Provides global logging functionality that can be injected into other modules.
- `GlobalApplication`: Provides global configurations and settings.


## Interceptors

- `RequestTracingInterceptor`: Tracks the lifecycle of requests, adding traceability and logging unique request IDs.
- `ApiRenderInterceptor`: Transforms API responses to include status details and other metadata.


## Default Behavior

By default, if no `excludedRoutes` are provided, the module will exclude all requests to the /health route from logging to reduce unnecessary log entries for health checks.

## Pretty Logs

If the `USE_PRETTY_LOG` environment variable is set to true, the logs will be formatted in a more readable, colorful format using pino-pretty.

```bash
USE_PRETTY_LOG=true
```

## Global Configuration

The module is set to be `global` by default, meaning that once it is included in a module, its services, providers, and interceptors are available throughout the entire application without needing to re-import it in other modules.