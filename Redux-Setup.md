## What does Redux do?
The Redux documentation states that Redux is a "predictable state container for JavaScript apps" such that it nicely manages the state of the JavaScript application in a clean and scaleable format. The motivation of Redux is to remove the complexity of state management and grant better control of the data flowing from the the front-end and back-end. This is especially useful for single page applications such as those built in React as asynchrony and direct DOM manipulation is removed but state management is left to the developer.
## Root Container Setup
To install Redux into the project open the install the base Redux modules ```redux``` and ```react-redux``` by typing:
```
npm install --save redux react-redux
```
Once these modules are installed, create a ```containers``` folder to hold the necessary container files that will be used later with Redux. In the ```containers``` folder directory, create a file called ```Root.js``` to set the base for Redux. The file should look somewhat like this:
```javascript
import React, { Component } from 'react';
import { BrowserRouter, Switch } from 'react-router-dom';
```
>```javascript
>import { Provider } from 'react-redux';
>```
```javascript
import App from '../components/App.js';
```
>```javascript
>import configureStore from '../store.js';
>const store = configureStore()
>```
```javascript
class Root extends Component {
  render () {
    return (
      <BrowserRouter>
        <Switch>
```
>```javascript
>          <Provider store = { store }>
>             <App />
>           </Provider>
>```
```javascript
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
   * meaning that there is only **one** store within the entire application
2. "The only way to change the state is to emit an action, an object describing what happened"
   * meaning that the **state is read-only**
3. "To specify how the state tree is transformed by actions, you write pure reducers"
   * meaning that to **changes to the state must be done by reducers**
## References
1. [Redux](https://redux.js.org)
2. [Redux Motivation](https://redux.js.org/introduction/motivation)
3. [Redux Three Principles](https://redux.js.org/introduction/threeprinciples)