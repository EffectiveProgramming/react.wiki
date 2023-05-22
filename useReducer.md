# Overview

- like a fancy `useState`
- mimics redux
- https://www.robinwieruch.de/javascript-reducer/

# Examples

### Reducer File

```javascript

function SomeReducer({ state, action }) {
   switch (action.type) {
      case 'GUESS':
         // some logic
         return {
            ...state,
            numberOfTries: state.numberOfTries + 1,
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

export const SomeContext = createContext();

function SomeProvider({children}) {

   const SomeInitialState = {
      numberOfTries: 4,
      randomValueToGuess: 83
   }

   const [state, dispatch] = useReducer(SomeReducer, SomeInitialState)

   const makeGuess = () => {
      const action = { type: 'GUESS', payload: 8 }
      dispatch(action)
   }

   // the following ends up "numberOfTries": numberOfTries ... etc
   const latestValues = {
      numberOfTries,
      randomValueToGuess
   }

   return (
      <SomeContext.Provider value={latestValues}>
         {children}
      </SomeContext.Provider>
   )

}

export default SomeProvider
```

### Component

```javascript

import { useContext, useEffect } from 'react'
import { SomeContext } from '../contexts/SomeContext'

function SomeComponent() {
   const { numberOfTries, randomValueToGuess } = useContext(SomeContext)
}

```