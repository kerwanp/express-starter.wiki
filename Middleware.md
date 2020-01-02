1. Create a new file called `<name>.middleware.ts` in the `src/middleware` folder
2. Create and export your Middleware:
```typescript
// src/middleware/hello.middleware.ts
export function helloMiddleware(req, res, next) {
    console.log('HELLO WORLD !');
    next()
}
```
3. Declare and use your Middleware in `src/middleware/middleware.ts` file:
   `loadPreMiddleware` is called before entering in the Router.
   `loadPostMiddleware` is called after entering in the Router.
```typescript
// src/middleware/middleware.ts
export function loadPreMiddleware(server: express.Express) { }

export function loadPostMiddleware(server: express.Express) {
    server.use(helloMiddleware)
}
```

> In this example, you will have `HELLO WORLD !` printed to the console every request.