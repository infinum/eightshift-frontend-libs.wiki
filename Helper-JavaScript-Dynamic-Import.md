Get and require all files fetched using `require.context` method.

Helper is located [here](https://github.com/infinum/eightshift-blocks/blob/develop/assets/dynamic-import.js).

Usage:

```js
// Find all blocks and require assets index.js inside it.
dynamicImport(require.context('./../../custom', true, /assets\/index.js$/));
```