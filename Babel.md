## What does Babel do?
Since many of the browsers use an older version of JavaScript but a lot of the newer node modules use a newer JavaScript syntax method like ES6 or ECMAScript 2015+, Babel is a compiler that helps convert this newer syntax to a readable format for browsers. This allows us to use the new syntax in development without having to wait for browser to support it. This is especially useful when developing for React as it uses the JSX syntax to embed HTML code into JavaScript and Babel compiles it into a format that is readable by the Browser.
## Installing Babel for use with Webpack
Babel can be used without Webpack through installing the correct packages and providing the necessary command line script to initialize Babel. However, Webpack is useful in that it manages the compiling aspects of Babel and other preprocessors so that you don't have to add enormous amounts of scripts to your ```package.json``` file. To use Babel with Webpack we will need to install a loader called ```babel-loader``` through NPM:
```
npm install --save-dev babel-loader @babel/core
```
This will allow for Webpack to use Babel through its loaders, to learn more about Webpack loaders click [here](https://webpack.js.org/concepts/#loaders).
## Installing Presets and Plugins for React and Redux
Once ```Babel-Loader``` is installed, you will need to install the preset and plugin modules for use later with React and Redux. This can be done by typing in:
```
npm install --save-dev @babel/preset-react @babel/plugin-proposal-object-rest-spread
```
The ```@babel/preset-react``` will install the necessary presets to work with React's JSX syntax while the ```@babel/plugin-proposal-object-rest-spread``` will add the plugins necessary to work with a spread operator used frequently later when developing for Redux.
## References
1. [What is Babel?](https://babeljs.io/docs/en/)
2. [Webpack Loaders](https://webpack.js.org/concepts/#loaders)
3. [Webpack babel-loader](https://webpack.js.org/loaders/babel-loader/)