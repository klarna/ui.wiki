When consuming the `ui` library you can choose to use React or [Preact](https://preactjs.com/). Preact is a React API compatible library but with a much smaller footprint, making your builds leaner.

When using React, just install `react` and `react-dom` in your project and it will work by default. When using Preact, you will have to alias it to replace react, so first install `preact` and `preact-compat`:

```sh
npm install preact preact-compat --save
```

Then, add the following to your webpack build:

```js
resolve: {
  alias: {
    react: "preact-compat",
    "react-dom": "preact-compat"
  }
}
```

## Preact gotchas

**TODO**