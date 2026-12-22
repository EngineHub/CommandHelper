To generate the OpenAPI spec, run these commands from this directory:

```sh
npm ci
npx --no-install tsp compile main.tsp --emit @typespec/openapi3
```

This uses the compiler and libraries pinned in the lockfile.