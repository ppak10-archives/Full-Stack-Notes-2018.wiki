## Node
## Installing Node
For Node.js 10, on linux node can be installed with the command:
```
wget -qO- https://deb.nodesource.com/setup_10.x | sudo -E bash -
```
```
sudo apt-get install -y nodejs
```
## Installing Node Package Manager
To install node package manager:
```
sudo apt install npm
```
## Adding Node Package Manager ([NPM](https://www.npmjs.com)) to project
In order to use React with Flask, you will need to use the node modules associated with React and this can be easily done through Node Package Manager. To install Node Package Manager (NPM) into the project, install NPM globally in your machine and type in the following command in your project directory:
```
npm init
```
This should create a ```package.json``` file which will contain the list of module dependencies that the project will rely on.
## References