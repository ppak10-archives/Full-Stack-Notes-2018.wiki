## What does Redux do?
The Redux documentation states that Redux is a "predictable state container for JavaScript apps" such that it nicely manages the state of the JavaScript application in a clean and scaleable format. The motivation of Redux is to remove the complexity of state management and grant better control of the data flowing from the the front-end and back-end. This is especially useful for single page applications such as those built in React as asynchrony and direct DOM manipulation is removed but state management is left to the developer.
## Root Container Setup
To install Redux into the project open the install the base Redux modules ```redux``` and ```react-redux``` by typing:
```
npm install --save redux react-redux
```
Once these modules are installed, create a ```containers``` folder to hold the necessary container files that will be used later with Redux. In the ```containers``` folder directory, create a file called ```Root.js``` to set the base for Redux. The file should look somewhat like this:

### [```Root.js```](https://github.com/ppak10/Flask-JavaScript-Notes/blob/master/flask-javascript/src/containers/Root.js)
```jsx
import React, { Component } from 'react';
import { BrowserRouter, Switch } from 'react-router-dom';
```
>```jsx
>import { Provider } from 'react-redux';
>```
```jsx
import App from '../components/App.js';
```
>```jsx
>import configureStore from '../store.js';
>const store = configureStore()
>```
```jsx
class Root extends Component {
  render () {
    return (
      <BrowserRouter>
        <Switch>
```
>```jsx
>          <Provider store = { store }>
>             <App />
>           </Provider>
>```
```jsx
        </Switch>
      </BrowserRouter>
    )
  }
}

export default Root;
```
Here the module ```react-redux``` provides the bindings that React needs when working with Redux. This includes the ```Provider``` which provides a reference to the state called ```store``` allowing React components to interact with the ```store``` through dispatching actions.
## Store Setup
As the previous ```Root.js``` file sets up the fundamentals needed to initialize Redux into React, we still need to provide the root container with a store to hold the state in. The state in Redux operates under [three prinicples](https://redux.js.org/introduction/threeprinciples):
1. "The state of your whole application is stored in an object tree within a single store"
   * The use of a **single store** within the entire application makes it easier to debug and inspect the application allowing for functionality such as undo and redo since the state in within a single tree
2. "The only way to change the state is to emit an action, an object describing what happened"
   * The **state is a read-only property** in that all changes to the state are centralized so that no race conditions occur and allows for actions which change the state can be logged, serialized, and stored for later debug use. 
3. "To specify how the state tree is transformed by actions, you write pure reducers"
   * **Changes to the state must be done with reducers** which are pure functions that take in an action and previous state to return the next state.
With this, the ```store``` in Redux is the object that brings ```actions``` and ```reducers``` together holding the application ```state``` and only allowing manipulation of the ```state``` through ```dispatches```. To create the store we create a new file called ```store.js```.

### [```store.js```](https://github.com/ppak10/Flask-JavaScript-Notes/tree/master/flask-javascript/src)
```jsx
import { createStore, applyMiddleware, compose } from 'redux';
import thunkMiddleware from 'redux-thunk';
import rootReducer from './reducers';

const composeEnhancers =
  typeof window === 'object' &&
  window.__REDUX_DEVTOOLS_EXTENSION_COMPOSE__ ?
    window.__REDUX_DEVTOOLS_EXTENSION_COMPOSE__({
      // Specify extension’s options like name, actionsBlacklist, actionsCreators, serialize...
    }) : compose;

const enhancer = composeEnhancers(
  applyMiddleware(
    thunkMiddleware
  ),
  // other store enhancers if any
);

function configureStore( preloadedState ) {
  return createStore( rootReducer, enhancer )
}

export default configureStore;
```
As of now, this file include more features than required in the form of asynchronous ```middleware``` that will be implemented later for website calls. For now the most important part of this file is the ```createStore``` method which takes the input of the ```rootReducer``` and ```enhancer``` to manager the type of store that it will create. In the next step we will look more in depth into how the basics of Redux works in the form of their [todo list example](https://redux.js.org/basics/exampletodolist).
## References
1. [Redux](https://redux.js.org)
2. [Redux Motivation](https://redux.js.org/introduction/motivation)
3. [Redux Three Principles](https://redux.js.org/introduction/threeprinciples)
4. [Redux Store](https://redux.js.org/basics/store)
5. [Redux Todo List](https://redux.js.org/basics/exampletodolist)