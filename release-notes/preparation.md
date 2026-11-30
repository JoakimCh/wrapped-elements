# Release preparation

The main wrapper and bonus helper source match the Dropbox originals after trimming surrounding whitespace.

The core idea: write native DOM construction directly in JavaScript, with a callable wrapper and fluent property setters rather than a template compiler.

```js
import {e} from './wrapped-elements.js'
document.body.append(
  e.h1('Hello'),
  e.p('Built with native DOM APIs'),
  e.button('Click me')
)
```

See the original readme for installation and examples. This is a browser library, not a virtual DOM or a framework. Calling a wrapper returns the underlying element; add() returns the wrapper. wrap() reuses a wrapper for a given element via WeakMap.

Before a stable release, verify event handling, custom elements, property chaining, wrapper reuse and accessibility with real browsers. No browser test was run during this preparation.
