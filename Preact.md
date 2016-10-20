When consuming the `ui` library you can choose to use React or Preact. When using React, just install `react` and `react-dom` in your project and it will work by default. When using Preact, you will have to alias it to replace react, so first install `preact` and `preact-compat`:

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