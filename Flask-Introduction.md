## Installing Python 3
To install Python 3 and Flask from terminal on Mac, follow these steps:
1. Install [Homebrew](https://brew.sh) if not already installed by pasting this command into the terminal prompt:
```
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```
2. Install [Python](https://www.python.org) with brew with the following command:
```
brew install python
```
>If there are is an error about non-writable directories:
>
>```
>Error: The following directories are not writable by your user: 
>/usr/local/share/man/man5 
>/usr/local/share/man/man7
>```
>Type in the following command:
>
>```
>sudo chown -R $(whoami) /usr/local/share/man/man5 /usr/local/share/man/man7
>```
At this point you should have the Python package installed and you can check the version by typing in:
```
python --version
```
This should output ```Python 2.7.10``` or something as it is looking at the Python 2 installation
To check the Python 3 version type in:
```
python3 --version
```
This should output something like ```Python 3.7.0``` as it is now referencing the Python 3 installation
If you do not see this you should install Python 3
To install Python 3 run the command:
```
brew install python3
```
This should install python3 if it has not already been installed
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
## References
1. [Install Python 3 on Mac OS X](https://wsvincent.com/install-python3-mac/)
2. [Install Flask](http://flask.pocoo.org/docs/1.0/installation/)
3. [Python Flask Tutorial: Full-Featured Web App Part 1 - Getting Started](https://www.youtube.com/watch?v=MwZwr5Tvyxo&list=PL-osiE80TeTs4UjLw5MM6OjgkjFeUxCYH&index=1)