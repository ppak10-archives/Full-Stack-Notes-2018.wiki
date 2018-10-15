## Installing Flask
Install [Flask](http://flask.pocoo.org) with pip3
To install flask type in:
```
pip3 install flask
```
To check that flask is installed run Python 3 with:
```
python3
```
Once Python 3 is running in the terminal import flask with:
```
import flask
```
If this process shows no errors, then flask has been correctly installed with pip3
Exit Python terminal with:
```
exit()
```
## Testing Flask
To run a flask app with environment variables create a simple ```hello.py``` in a folder or clone from the Hello-World branch in the repository
After either creating or cloning the ```hello.py``` file, its contents should include:
```python
from flask import Flask

app = Flask(__name__)

@app.route("/")
def hello():
    return "<h1>Hello World</h1>"

if __name__ == '__main__':
    app.run(debug=True)
```
## Running Flask through Environment Variables
After verifying the contents of the file are as follows, open terminal and cd into the folder containing ```hello.py``` and type in the following command:
```
export FLASK_APP = hello.py
```
If using a windows machine, type in:
```
set FLASK_APP = hello.py
```
This should set the environment variable for Flask to run the app in ```hello.py``` and run flask by entering:
```
flask run
``` 
This should output:
```
 * Serving Flask app "hello.py"
 * Environment: production
   WARNING: Do not use the development server in a production environment.
   Use a production WSGI server instead.
 * Debug mode: off
 * Running on http://127.0.0.1:5000/ (Press CTRL+C to quit)
```
Showing that the Flask app is running correctly on ```localhost:5000``` with debug mode off
## Running Flask with Debug
To run with debug mode, call the script directly with the command:
```
python3 hello.py
```
This should output:
```
 * Serving Flask app "hello" (lazy loading)
 * Environment: production
   WARNING: Do not use the development server in a production environment.
   Use a production WSGI server instead.
 * Debug mode: on
 * Running on http://127.0.0.1:5000/ (Press CTRL+C to quit)
 * Restarting with stat
 * Debugger is active!
 * Debugger PIN: ***-***-***
```
Showing that the Flask app is running correctly with debug mode on
To change the debug environment variable manually, type in:
```
export FLASK_DEBUG = 1
```
The value of ```1``` sets debug to true and the value of ```0``` sets debug to false
## References
1. [Install Flask](http://flask.pocoo.org/docs/1.0/installation/)
2. [Flask Hello World](http://flask.pocoo.org)
3. [Python Flask Tutorial: Full-Featured Web App Part 1 - Getting Started](https://www.youtube.com/watch?v=MwZwr5Tvyxo&list=PL-osiE80TeTs4UjLw5MM6OjgkjFeUxCYH&index=1)