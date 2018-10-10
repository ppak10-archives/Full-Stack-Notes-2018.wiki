## Folders and Files
The project uses a mix of both Python and JavaScript packages and modules and therefore the structure of this repository is as follows.
```
Flask-JavaScript-Notes
├── LICENSE
├── README.md
├── dev.sh
├── flask-javascript
│   ├── README.md
│   ├── index.html
│   ├── node_modules
│   ├── package-lock.json
│   ├── package.json
│   ├── run.py
│   ├── server
│   │   ├── README.md
│   │   ├── __init__.py
│   │   ├── base
│   │   │   ├── __init__.py
│   │   ├── config.py
│   │   ├── static
│   │   │   └── js
│   │   │       └── bundle.js
│   │   └── templates
│   │       └── layout.html
│   ├── src
│   │   ├── README.md
│   │   ├── actions
│   │   ├── components
│   │   │   ├── App.js
│   │   ├── containers
│   │   ├── index.js
│   │   ├── pages
│   │   ├── reducers
│   │   ├── store.js
│   │   └── style
│   └── webpack.config.js
├── install.sh
└── run.sh

```
## Adding Node Package Manager ([NPM](https://www.npmjs.com)) to project
In order to use React with Flask, you will need to use the node modules associated with React and this can be easily done through Node Package Manager. To install Node Package Manager (NPM) into the project, install NPM globally in your machine and type in the following command in your project directory:
```
npm init
```
This should create a ```package.json``` file which will contain the list of module dependencies that the project will rely on.
## Flask Package Structure