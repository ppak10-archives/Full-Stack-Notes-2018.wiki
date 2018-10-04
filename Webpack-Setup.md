## Why was Webpack added to this project?
In order for this project to function properly, we will use Webpack as a tool to package the React ```.jsx``` files in a readable format for the browser. For the process of integrating React into Flask, I followed a few steps from ***[The Ultimate Flask Front-End](https://realpython.com/the-ultimate-flask-front-end/)*** . However, in their method of attaching React to Flask they used [Bower](https://bower.io) in addition to NPM. For this project I decided to just use NPM as my primary package manager as from doing a bit a research, I did not see Bower offering anything that NPM could not do. More reasons could be found [here](https://www.quora.com/Why-use-Bower-when-there-is-npm) on why I did not decide to add Bower as an extra package manager. However, one thing that Bower did do was automatically package the code for the browser so that the user does not have to fiddle with Webpack. Since NPM does not automatically do that, we need to add and configure Webpack ourself so that the code is readable for the browser.
## Installing Webpack
To install Webpack cd into the project directory and type in the command:
```
npm install --save-dev webpack webpack-cli
```
This will add the necessary node modules for Webpack and install the required dependencies
In the ```package.json``` file add ```"build": "webpack"``` to the ```"scripts"``` portion of the file so that the file looks something like this:
```json
"description": "Node package manager for Flask-React web server",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1",
    "build": "webpack"
  },
  "repository": {
    "type": "git",
    "url": "git+https://github.com/ppak10/Flask-React-Notes.git"
  },
  "author": "ppak10",
```
This should allow for you to type in the command ```npm run build``` to run and build a Webpack bundle, however to do this we must first configure the settings that Webpack will use. 
## Configuring Webpack
To configure Webpack, we need to add a new file to the project directory called ```webpack.config.js```. This is because Webpack assumes that the entry point of project is at ```src/index``` and corresponding output is ```dist/main.js```. Although the entry point is the same we will need to change the output directory of Webpack in the config file. The config file for Webpack should look something like this:
```javascript
module.exports = {
  entry: './src',
  output: {
    path: __dirname + '/server/static/js',
    filename: 'bundle.js',
  },
  resolve: {
    extensions: ['.js', '.jsx']
  },
  module: {
    rules: [
      {
        test: /\.jsx?$/,
        exclude: /node_modules/,
        use: {
          loader: 'babel-loader',
          options: {
            presets: ['@babel/preset-react'],
            plugins: ['@babel/plugin-proposal-object-rest-spread']
          }
        }
      }
    ]
  }
};
```
More information on Webpack's config file could be found [here](https://webpack.js.org/configuration/) but the majority of it is self explanatory. The modules however should not work yet as they will be implemented later with the addition of Babel.
## References
1. [The Ultimate Flask Front-End Part-1](https://realpython.com/the-ultimate-flask-front-end/)
2. [Why use Bower when there is npm?](https://www.quora.com/Why-use-Bower-when-there-is-npm)
3. [WHAT IS WEBPACK, HOW DOES IT WORK? | Webpack 2 Basics Tutorial](https://www.youtube.com/watch?v=GU-2T7k9NfI&list=PL55RiY5tL51rcCnrOrZixuOsZhAHHy6os)
4. [Webpack Configuration](https://webpack.js.org/configuration/)