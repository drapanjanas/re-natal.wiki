## What is the `:>` operator I keep seeing?

The bird beck operator (colon-larger-than) is Reagent syntax for native React interop.

`:>` signals to Reagent that the following element of the vector will be interpreted as a React (not reagent) component. This allows you to use native components from React Native or from 3rd party js libraries

```
[:> view props ...]
```

is functionally equivalent to

```
(def view (r/adapt-react-class (.-View rn)))

[view props ...]
```
