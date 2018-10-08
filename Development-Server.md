## Current Flask Setup
At this point in the development process, we are still mainly only interested in getting the front-end of the web server to operate correctly. Thus, for now we are just using only the basic properties of the Flask web framework. Currently we have Flask simply outputting a HTML page that references a static ```bundle.js``` file that contains all of the JavaScript code. This makes development rather tedious as changes to the JavaScript front-end will have to be continuously reprocessed in order to display changes in the new ```bundle.js``` file. On top of this the Flask server sometimes does not refresh the static files unless asked to by the browser which forces us to either hard reload the page with ```ctrl+shift+R``` or going into setting to clear browser history and date. This setup is not optimal for JavaScript development but luckily Webpack solves this problem through its development server.
## Installing the Development Server
The Webpack development server acts as a separate server that simply runs what is outputted in the ```bundle.js``` file and also display the saved changes at real-time. This is particularly useful as it allows us to develop and make changes to the front-end much faster than if we were just using the previous process with Flask.
To install the Webpack development server open terminal and cd into the project directory and type in the command:
```
npm install --save-dev webpack-dev-server
```
Once that module is installed, add the following script to the ```package.json``` file:
```
"dev": "webpack-dev-server"
```
This will start the Webpack development server with the command:
```
npm run dev
```
## Configuring the Development Server
In order for the Webpack development server to work properly, we need to add some files and configure some settings. Open the ```webpack.config.js``` file and add the following settings:

### [```webpack.config.js```](https://github.com/ppak10/Flask-JavaScript-Notes/blob/master/flask-javascript/webpack.config.js)
```jsx
module.exports = {
  mode: 'production',
```
>```jsx
>  devServer:{
>    historyApiFallback: true,
>    port: 9000
>  },
>```
```jsx
  entry: ['@babel/polyfill','./src'],
  output: {
    path: __dirname + '/server/static/js',
    filename: 'bundle.js',
  },
  resolve: {
    extensions: ['.js', '.jsx']
  },
  module: {
    rules: [
```
This will allow for the Webpack development server to run on port 9000 and defers routing to React-Router (which will be added later)if the page is reloaded. With this we also need to add another HTML file for the Webpack development server to use as a base for the JavaScript bundle. In the main directory of the project, add the file ```index.html``` with the following contents:

### [```index.html```](https://github.com/ppak10/Flask-JavaScript-Notes/blob/master/flask-javascript/index.html)
```html
<!DOCTYPE html>
<html lang="en" dir="ltr">
  <head>
    <meta charset="utf-8">
    <title>Development Server</title>
  </head>
  <body>
    <div id="root"></div>
    <script src="./bundle.js"></script>
  </body>
</html>
```
The Webpack development server will automatically use the ```index.html``` file for the loading of the webpage and use the ```<script src="./bundle.js"></script>``` script tag to reference the ```bundle.js``` file that has been stored in memory. With this the development server should run properly as the HTML file will reference the ```bundle.js``` script and use the ```<div id="root"></div>``` marked with the ```id="root"``` id tag as the source for instantiating the React app.
## References
1. [USING THE WEBPACK DEV SERVER | Webpack 2 Basics Tutorial](https://www.youtube.com/watch?v=HNRt0lODCQM)
2. [Webpack Development Server](https://webpack.js.org/configuration/dev-server/)
3. [How to configure webpack dev server with react router dom v4?](https://stackoverflow.com/questions/44805562/how-to-configure-webpack-dev-server-with-react-router-dom-v4?rq=1)