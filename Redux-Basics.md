## Todo List Example
Redux has provided an example to show the basic of how actions, reducers, and store work together in the form of a [Todo List](https://redux.js.org/basics/exampletodolist). The example shows the integration of both React and Redux into a simple application and this repository includes a form of this Todo List example under the the Examples dropdown menu. 
## Entry Point
This example uses a file called ```index.js``` as the main entry point for the Todo List to instantiate React, Redux, and the related store.

### ```index.js```
```jsx
import React from 'react'
import { render } from 'react-dom'
import { Provider } from 'react-redux'
import { createStore } from 'redux'
import rootReducer from './reducers'
import App from './components/App'
​
const store = createStore(rootReducer)
​
render(
  <Provider store={store}>
    <App />
  </Provider>,
  document.getElementById('root')
)
```
## Action Creators
The actions in Redux are payloads of information that are sent form the application to the store, in Redux these can only be sent with ```store.dispatch()``` The following ```index.js``` file within the ```actions``` folder shows the actions that will be used in the Todo List:

### ```actions/index.js```
```jsx
let nextTodoId = 0
export const addTodo = text => ({
  type: 'ADD_TODO',
  id: nextTodoId++,
  text
})
​
export const setVisibilityFilter = filter => ({
  type: 'SET_VISIBILITY_FILTER',
  filter
})
​
export const toggleTodo = id => ({
  type: 'TOGGLE_TODO',
  id
})
​
export const VisibilityFilters = {
  SHOW_ALL: 'SHOW_ALL',
  SHOW_COMPLETED: 'SHOW_COMPLETED',
  SHOW_ACTIVE: 'SHOW_ACTIVE'
}
```
## References
1. [Redux Todo List](https://redux.js.org/basics/exampletodolist)
2. [Redux Actions](https://redux.js.org/basics/actions)