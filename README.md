# nestjs

## 1. Module
- A module is the basic building block of a NestJS application.
- It groups related controllers, providers (services), and other modules.
- Defined using the `@Module()` decorator.
- Example: `AppModule`, `UsersModule`.

## 2. Controller
- A controller handles incoming HTTP requests and returns responses.
- It defines routes like `GET`, `POST`, `PUT`, etc.
- Defined using the `@Controller()` decorator.
- Example: handling `/users` endpoints.

## 3. Provider (Service)
- A provider contains business logic.
- Most commonly used as services.
- Can be injected into controllers or other providers using dependency injection.
- Defined using `@Injectable()`.

## 4. Dependency Injection (DI)
- NestJS has a built-in dependency injection system.
- It automatically provides instances of services where needed.
- Improves testability and code organization.

## 5. DTO (Data Transfer Object)
- A DTO defines the shape of data sent or received.
- Commonly used for request validation.
- Usually implemented as a TypeScript class.

## 6. Pipe
- A pipe transforms or validates input data.
- Common uses: validation, parsing numbers, trimming strings.
- Example: `ValidationPipe`.

## 7. Guard
- A guard controls access to routes.
- Used for authentication and authorization.
- Runs before the route handler.
- Example: JWT Auth Guard.

## 8. Interceptor
- An interceptor runs before and after method execution.
- Used for logging, response transformation, and performance tracking.

## 9. Middleware
- Middleware runs before the request reaches controllers.
- Used for tasks like logging or modifying requests.
- Similar to Express middleware.

## 10. Exception Filter
- An exception filter handles errors globally or locally.
- Used to customize error responses.

## 11. Spec (Test Files)
- Spec files are used for testing.
- Usually written with Jest.
- Example: `users.service.spec.ts`.
- Used for unit and integration tests.

## 12. Entity (Optional – with ORM)
- An entity represents a database table.
- Commonly used with TypeORM or Prisma.

## 13. main.ts
- The entry point of the application.
- Creates the Nest application and starts the server.
