## Project Structure
The project uses a mix of both Python and JavaScript libraries so towards the end, the repository should look something like this:
```
Full-Stack-Notes
├── dev.sh
├── install.sh
├── run.sh
└── flask-javascript
    ├── webpack.config.js
    ├── index.html
    ├── package-lock.json
    ├── package.json
    ├── run.py
    ├── node_modules
    ├── config
    │   ├── common.js
    │   ├── dev.js
    │   └── prod.js
    ├── server
    │   ├── __init__.py
    │   ├── config.py
    │   ├── base
    │   │   └── __init__.py
    │   ├── static
    │   │   ├── dist
    │   │   └── models
    │   └── templates
    │       └── layout.html
    └── src
        ├── index.js
        ├── store.js
        ├── actions
        ├── components
        │   └── App.js
        ├── containers
        │   └── Root.js
        ├── pages
        ├── reducers
        └── style
```
## Wiki Outline
1. [Introduction](https://github.com/ppak10/Full-Stack-Notes/wiki/Introduction)
   1. Flask Introduction
      1. [Getting Started](https://github.com/ppak10/Full-Stack-Notes/wiki/Getting-Started)
      2. [Hello World](https://github.com/ppak10/Full-Stack-Notes/wiki/Hello-World)
2. JavaScript Front-end
   1. [Project Structure](https://github.com/ppak10/Full-Stack-Notes/wiki/Project-Structure)
   2. [Webpack Setup](https://github.com/ppak10/Full-Stack-Notes/wiki/Webpack-Setup)
      1. [Config](https://github.com/ppak10/Full-Stack-Notes/wiki/Config)
      2. [Babel](https://github.com/ppak10/Full-Stack-Notes/wiki/Babel)
      3. [Development Server](https://github.com/ppak10/Full-Stack-Notes/wiki/Development-Server)
   3. [Style Setup](https://github.com/ppak10/Full-Stack-Notes/wiki/Style-Setup)
      1. [Sass Preprocessor](https://github.com/ppak10/Full-Stack-Notes/wiki/Sass-Preprocessor)
      2. [Bootstrap Framework](https://github.com/ppak10/Full-Stack-Notes/wiki/Bootstrap-Framework)
      3. [Font Awesome](https://github.com/ppak10/Full-Stack-Notes/wiki/Font-Awesome)
   4. [React Setup](https://github.com/ppak10/Full-Stack-Notes/wiki/React-Setup)
      1. [React Router](https://github.com/ppak10/Full-Stack-Notes/wiki/React-Router)
      2. [Basics: Tic Tac Toe](https://github.com/ppak10/Full-Stack-Notes/wiki/React-Basics)
   5. [Redux Setup](https://github.com/ppak10/Full-Stack-Notes/wiki/Redux-Setup)
      1. [Basics: Todo List](https://github.com/ppak10/Full-Stack-Notes/wiki/Redux-Basics)
      2. [Async: Reddit](https://github.com/ppak10/Full-Stack-Notes/wiki/Redux-Async)
      3. [Mix: Subreddits](https://github.com/ppak10/Full-Stack-Notes/wiki/Redux-Mix)
      4. [API: Medium](https://github.com/ppak10/Full-Stack-Notes/wiki/Redux-API)
   6. Performance
      1. [Code Splitting](https://github.com/ppak10/Full-Stack-Notes/wiki/Code-Splitting)
3. Python Back-end