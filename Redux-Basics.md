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
## Actions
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
## Reducers
Reducers are used to specify how the application's state will respond to actions sent into the store. In this Todo List example, the application makes use of three files, two hold the reducers and one to combine the reducers into one root reducer.

### ```reducers/todo.js```
```jsx
const todos = (state = [], action) => {
  switch (action.type) {
    case 'ADD_TODO':
      return [
        ...state,
        {
          id: action.id,
          text: action.text,
          completed: false
        }
      ]
    case 'TOGGLE_TODO':
      return state.map(todo =>
        (todo.id === action.id)
          ? {...todo, completed: !todo.completed}
          : todo
      )
    default:
      return state
  }
}
​
export default todos
```

### ```reducers/visibilityFilter.js```
```jsx
import { VisibilityFilters } from '../actions'
​
const visibilityFilter = (state = VisibilityFilters.SHOW_ALL, action) => {
  switch (action.type) {
    case 'SET_VISIBILITY_FILTER':
      return action.filter
    default:
      return state
  }
}
​
export default visibilityFilter
```

### ```reducers/index.js```
```jsx
import { combineReducers } from 'redux'
import todos from './todos'
import visibilityFilter from './visibilityFilter'
​
export default combineReducers({
  todos,
  visibilityFilter
})
```
## Components
In Redux, components that do not hold state data are referred to as "Stateless", "Presentational", or "Dumb" components. In this example, there are five components; four of which are components are used to present the Todo List and one to hold the React app component.

### ```components/Todo.js```
```jsx
import React from 'react'
import PropTypes from 'prop-types'
​
const Todo = ({ onClick, completed, text }) => (
  <li
    onClick={onClick}
    style={ {
      textDecoration: completed ? 'line-through' : 'none'
    }}
  >
    {text}
  </li>
)
​
Todo.propTypes = {
  onClick: PropTypes.func.isRequired,
  completed: PropTypes.bool.isRequired,
  text: PropTypes.string.isRequired
}
​
export default Todo
```

### ```components/TodoList.js```
```jsx
import React from 'react'
import PropTypes from 'prop-types'
import Todo from './Todo'
​
const TodoList = ({ todos, toggleTodo }) => (
  <ul>
    {todos.map(todo =>
      <Todo
        key={todo.id}
        {...todo}
        onClick={() => toggleTodo(todo.id)}
      />
    )}
  </ul>
)
​
TodoList.propTypes = {
  todos: PropTypes.arrayOf(
    PropTypes.shape({
      id: PropTypes.number.isRequired,
      completed: PropTypes.bool.isRequired,
      text: PropTypes.string.isRequired
    }).isRequired
  ).isRequired,
  toggleTodo: PropTypes.func.isRequired
}
​
export default TodoList
```

### ```components/Link.js```
```jsx
import React from 'react'
import PropTypes from 'prop-types'
​
const Link = ({ active, children, onClick }) => (
  <button
     onClick={onClick}
     disabled={active}
     style={{
         marginLeft: '4px',
     }}
  >
    {children}
  </button>
)
​
Link.propTypes = {
  active: PropTypes.bool.isRequired,
  children: PropTypes.node.isRequired,
  onClick: PropTypes.func.isRequired
}
​
export default Link
```

### ```components/Footer.js```
```jsx
import React from 'react'
import FilterLink from '../containers/FilterLink'
import { VisibilityFilters } from '../actions'
​
const Footer = () => (
  <div>
    <span>Show: </span>
    <FilterLink filter={VisibilityFilters.SHOW_ALL}>
      All
    </FilterLink>
    <FilterLink filter={VisibilityFilters.SHOW_ACTIVE}>
      Active
    </FilterLink>
    <FilterLink filter={VisibilityFilters.SHOW_COMPLETED}>
      Completed
    </FilterLink>
  </div>
)
​
export default Footer
```

### ```components/App.js```
```jsx
import React from 'react'
import Footer from './Footer'
import AddTodo from '../containers/AddTodo'
import VisibleTodoList from '../containers/VisibleTodoList'
​
const App = () => (
  <div>
    <AddTodo />
    <VisibleTodoList />
    <Footer />
  </div>
)
​
export default App
```
## Containers
In Redux containers are used as components that interact with the store in order to pass them into the components.

### ```containers/VisibleTodoList.js```
```jsx
import { connect } from 'react-redux'
import { toggleTodo } from '../actions'
import TodoList from '../components/TodoList'
import { VisibilityFilters } from '../actions'
​
const getVisibleTodos = (todos, filter) => {
  switch (filter) {
    case VisibilityFilters.SHOW_ALL:
      return todos
    case VisibilityFilters.SHOW_COMPLETED:
      return todos.filter(t => t.completed)
    case VisibilityFilters.SHOW_ACTIVE:
      return todos.filter(t => !t.completed)
    default:
      throw new Error('Unknown filter: ' + filter)
  }
}
​
const mapStateToProps = state => ({
  todos: getVisibleTodos(state.todos, state.visibilityFilter)
})
​
const mapDispatchToProps = dispatch => ({
  toggleTodo: id => dispatch(toggleTodo(id))
})
​
export default connect(
  mapStateToProps,
  mapDispatchToProps
)(TodoList)
```

### ```containers/FilterLink.js```
```jsx
import { connect } from 'react-redux'
import { setVisibilityFilter } from '../actions'
import Link from '../components/Link'
​
const mapStateToProps = (state, ownProps) => ({
  active: ownProps.filter === state.visibilityFilter
})
​
const mapDispatchToProps = (dispatch, ownProps) => ({
  onClick: () => dispatch(setVisibilityFilter(ownProps.filter))
})
​
export default connect(
  mapStateToProps,
  mapDispatchToProps
)(Link)
```

### ```containers/AddTodo.js```
```jsx
import React from 'react'
import { connect } from 'react-redux'
import { addTodo } from '../actions'
​
const AddTodo = ({ dispatch }) => {
  let input
​
  return (
    <div>
      <form
        onSubmit={e => {
          e.preventDefault()
          if (!input.value.trim()) {
            return
          }
          dispatch(addTodo(input.value))
          input.value = ''
        }}
      >
        <input ref={node => input = node} />
        <button type="submit">
          Add Todo
        </button>
      </form>
    </div>
  )
}
​
export default connect()(AddTodo)
```
## References
1. [Redux Todo List](https://redux.js.org/basics/exampletodolist)
2. [Redux Actions](https://redux.js.org/basics/actions)
3. [Redux Reducers](https://redux.js.org/basics/reducers)