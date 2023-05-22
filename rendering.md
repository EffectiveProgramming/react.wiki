# What are the rules around rendering react components

There are [4 reasons](https://www.developerway.com/posts/react-re-renders-guide) a react component will re-render

1. If a parent re-renders, then the children will re-render. Re-rendering cascades.
1. If a component includes `useState` and the state changes, then the component will re-render.
1. If a component includes `useContext` and the context changes, then the component will re-render.
1. If a component includes a hook (like `useReducer`) that itself, includes `useState` or `useContext` and either of those 2 change within the hook, then the _host_ component will re-render

### TL;DR

- change in `useState` and `useContext` trigger re-renders
- in the component or in hooks used by the component
- re-renders cascade

### Props

- a component does **not** automatically re-render when its `props` change
- note that `props` are passed _into_ the component via parent components
- if a parent component re-renders, then the child component will re-render ... but not because the child's props changed but rather, because the parent re-rendered

# References

- https://codesandbox.io/s/part2-1-re-renders-because-of-state-ngh8uc?file=/src/App.tsx
