# Overview

- like a fancy `useState`
- mimics redux

```
const SomeInitialState = {
   count: 4,
   isLoading: 3
}

const [value, dispatch] = useReducer(SomeContext, SomeInitialState)


```