# ExceptionsModule
The `ExceptionsModule` provides global exception handling for both HTTP and GraphQL contexts in a NestJS application. 
It can be customized to perform additional operations before and after transforming exceptions. Here’s a step-by-step guide on how to use and customize the module:

### Install and Import the ExceptionsModule

To use the `ExceptionsModule`, import it in your application’s root module or any other module where you need global exception handling.

```typescript
import { Module } from '@nestjs/common';
import { ExceptionsModule } from './exceptions.module';

@Module({
  imports: [
    ExceptionsModule.forRootAsync({
      options: {
        // You can define custom exception-handling options here
        shouldShowSuccessStatusCode: true,
      },
    }),
  ],
})
export class AppModule {}
```

### Customizing the ExceptionsModule Options

You can customize the module by providing options such as hooks to handle events before and after an exception is transformed, as well as controlling whether successful status codes should be shown in error responses.

Available Options:

- `beforeTransformException`: A hook to perform actions before the exception is transformed.
- `afterTransformException`: A hook to perform actions after the exception has been transformed.
- `shouldShowSuccessStatusCode`: A boolean flag to show a success status code (200 OK) even when an exception occurs (except 5xx errors).

```typescript
import { Module } from '@nestjs/common';
import { ExceptionsModule } from './exceptions.module';

@Module({
  imports: [
    ExceptionsModule.forRootAsync({
      options: {
        shouldShowSuccessStatusCode: false, // Return appropriate error status codes
        beforeTransformException: async (request, exception) => {
          // Custom logic before transforming the exception
          console.log('Before transforming exception:', exception);
        },
        afterTransformException: async (request, transformedException, exception) => {
          // Custom logic after transforming the exception
          console.log('After transforming exception:', transformedException);
        },
      },
    }),
  ],
})
export class AppModule {}
```

### Handling Exceptions in Different Contexts

The GlobalExceptionFilter handles exceptions from both HTTP and GraphQL contexts. You don’t need to configure anything specific for each context as the filter automatically detects the request type.

- **HTTP** requests: Transformed exceptions will be sent as HTTP responses with a consistent format.
- **GraphQL** requests: Transformed exceptions will be handled and returned as GraphQL errors.


### Logging Exceptions

The module includes a `logException` helper function to log exceptions with additional context information. This can be customized or extended depending on your logging needs.

