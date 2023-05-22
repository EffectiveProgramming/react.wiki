# Overview

- like a fancy `useState`
- mimics redux
- https://www.robinwieruch.de/javascript-reducer/

# Examples

### Reducer File

```javascript

function SomeReducer({ state, action }) {
   switch (action.type) {
      case 'GET_NUMBER_OF_PEOPLE':
         // some logic
         return {
            ...state,
            numberOfPeople: action.payload,
         }
      default:
         return state
   }
}

export default SomeReducer
```

### Context File

- note that reducers can be used by Components
- this specific example just happens to use it in a Context

```javascript

import { createContext, useReducer } from 'react'
import SomeReducer from './SomeReducer'

const SomeContext = createContext();

export function SomeProvider({children}) {

   const SomeInitialState = {
      numberOfPeople: 0
   }

   const [state, dispatch] = useReducer(SomeReducer, SomeInitialState)

   const fetchPeople = () => {
      const response = fetch(...)
      const data = response.json()
      const action = { type: 'GET_NUMBER_OF_PEOPLE', payload: length(data.people) }
      dispatch(action)
   }

   const latestValues = {
      numberOfPeople: state.numberOfPeople,
      fetchPeople
   }

   return (
      <SomeContext.Provider value={latestValues}>
         {children}
      </SomeContext.Provider>
   )

}

export default SomeContext
```

### Component

- the component pulls in the context to handle state management
- when the context changes, the component will re-render
- but really, the state is changing, in the context, causing the component to re-render

```javascript

import { useContext, useEffect } from 'react'
import SomeContext from '../context/SomeContext'

function SomeComponent() {

   // notice, unlike useState and useReducer
   // useContext returns an object, not an array
   const { numberOfPeople, fetchPeople } = useContext(SomeContext)

   useEffect(() => {
      fetchPeople()
   }, [])

   return (
      <div>
         <div>{numberOfPeople}</div>
      </div>
   )
}

export default SomeComponent

```

### App

- or just some component _higher_ than the current
- we have to pull in a Provider
- note that the provider is not the default export of the context

```javascript

import { SomeProvider } from '../context/SomeContext'

function App() {

   // ...

   return (
      <SomeProvider>
         // ...
      </SomeProvider>
   )

}

export default App

```