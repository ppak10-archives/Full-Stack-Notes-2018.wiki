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