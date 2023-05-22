# Overview

- associates state with a component
- updates to the state will cause the component to re-render
- [not meant to be accessed by other components](https://stackoverflow.com/questions/53451584/is-it-possible-to-share-states-between-components-using-the-usestate-hook-in-r)
- `useState` itself can only be invoked from within a react component
- can be used [multiple times](https://bionicjulia.com/blog/generating-multiple-react-usestate-hooks) within a component

# Example

```jsx
function ExampleComponent() {

   const [count, setCount] = useState(0)
   const [name, setName] = useState('')

   const randomNameGenerator = () => {
      // return random name
   }

   return (
      <div>{count}</div>
      <div>{name}</div>
      <button onClick={() => setCount(count+1)} />
      <button onClick={() => setName(randomNameGenerator())} />
   )

}

export default ExampleComponent
```