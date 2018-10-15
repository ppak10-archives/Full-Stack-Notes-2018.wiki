## Folders and Files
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
## Adding Node Package Manager ([NPM](https://www.npmjs.com)) to project
In order to use React with Flask, you will need to use the node modules associated with React and this can be easily done through Node Package Manager. To install Node Package Manager (NPM) into the project, install NPM globally in your machine and type in the following command in your project directory:
```
npm init
```
This should create a ```package.json``` file which will contain the list of module dependencies that the project will rely on.
## Flask Package Structure