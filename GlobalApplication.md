The `GlobalApplication` class is a helper utility that streamlines the bootstrapping process of a NestJS application. It provides a structured way to initialize and manage the application lifecycle, handle CORS options, and run pre/post startup hooks. This class ensures that the application is bootstrapped only once and provides easy access to the app instance, URL, and directory information throughout its lifecycle.

## Key Features
- Bootstrap Once: Prevents multiple bootstrapping of the application, ensuring it runs only once.
- Pre and Post Start Hooks: Allows running custom logic before and after the application is started.
- CORS Support: Configurable Cross-Origin Resource Sharing (CORS) with flexible options.
- Global Access: Provides static methods to access the application instance, its URL, and the directory from anywhere in the application.

## How to Use

### Import and Initialize the Class

You can use the GlobalApplication class to bootstrap your NestJS application. The bootstrap method is asynchronous and should be called with the necessary configuration options.

```typescript
import { GlobalApplication } from '@lib/nest-app'

async function bootstrap() {
  await GlobalApplication.bootstrap({
    appDirName: __dirname,
    initApp: async () => {
      const app = await NestFactory.create(AppModule)
      return app
    },
    onBeforeStartApp: async (app) => {
      // Optional: Perform any pre-start operations
    },
    onAfterStartedApp: async (app, appUri) => {
      console.log(`App started at ${appUri}`)
    },
    options: {
      cors: {
        origin: ['https://example.com'],  // Custom CORS configuration
        credentials: true,
      },
    },
  })
}

bootstrap()
```

### Configuration Options for Bootstrapping

The bootstrap method accepts an object of type `IBootstrapAppOptions`. Below is a detailed explanation of the available configuration options:

| Parameter         | Type                                                | Description                                                                                        |
|-------------------|-----------------------------------------------------|----------------------------------------------------------------------------------------------------|
| appDirName        | `string`                                            | The directory name of the application (useful for logging and context).                            |
| initApp           | `() => Promise<T>`                                  | A function that initializes the NestJS application and returns the application instance.           |
| onBeforeStartApp  | `(application: T) => Promise<void>`                 | Optional hook to execute custom logic before the application starts (e.g., initializing services). |
| onAfterStartedApp | `(application: T, appUri: string) => Promise<void>` | Optional hook to execute logic after the application has started (e.g., logging the app URL).      |
| options           | `{ cors?: CorsOptions }`                            | CorsOptionsDelegate                                                                                |

## Static Methods

### `GlobalApplication.app<T = INestApplication>(): T`

This static method returns the initialized NestJS application instance. It can be used globally throughout your application to access the app object.

#### Example:

```typescript
const app = GlobalApplication.app()
app.useGlobalPipes(new ValidationPipe())
```

### `GlobalApplication.appUrl(): string`

Returns the URL where the application is running. This is useful for logging, setting up frontend integrations, or monitoring services.

```typescript
console.log(`Application URL: ${GlobalApplication.appUrl()}`)
```

### GlobalApplication.appDir(): string

Returns the directory name where the application is running. This can be useful for context logging or file management within the app.

```typescript
console.log(`App Directory: ${GlobalApplication.appDir()}`)
```

## CORS Configuration

The GlobalApplication class provides flexible support for enabling CORS (Cross-Origin Resource Sharing). You can choose from three configurations:

	1.	Enable CORS with Default Settings:
By passing true to the cors option, CORS will be enabled with default settings (credentials: true, origin: '*').

options: {
  cors: true,  // Enable CORS with default settings
}


	2.	Disable CORS:
Set cors to false to disable CORS.

options: {
  cors: false,  // Disable CORS
}


	3.	Custom CORS Settings:
Provide custom CORS options such as allowed origins, methods, and credentials.

options: {
  cors: {
    origin: 'https://example.com',
    methods: 'GET,HEAD,PUT,PATCH,POST,DELETE',
    credentials: true,
  },
}



Error Handling

If you attempt to bootstrap the application more than once, the class throws an InternalServerErrorException with the message: "App already bootstrapped". This ensures the application is initialized only once during its lifecycle.

### Example Application with Bootstrap

Here’s an example that uses all hooks and settings:

```typescript
import { GlobalApplication } from '@lib/nest-app'

async function bootstrap() {
  await GlobalApplication.bootstrap({
    appDirName: __dirname,
    initApp: async () => {
      const app = await NestFactory.create(AppModule)
      return app
    },
    onBeforeStartApp: async (app) => {
      // Perform any service initialization here
      console.log('App is about to start...')
    },
    onAfterStartedApp: async (app, appUri) => {
      console.log(`App started successfully at ${appUri}`)
    },
    options: {
      cors: {
        origin: ['https://example.com'],
        credentials: true,
      },
    },
  })
}

bootstrap()
```