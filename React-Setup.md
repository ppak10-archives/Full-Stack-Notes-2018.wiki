## Why use React?
When creating a website that has multiple pages, templating HTML pages become very cumbersome when trying to duplicate the HTML code for parts to different pages with the addition of navigation bars and footers. Flask does the bare minimum for this in the integrated templating engine, [Jinja2](http://jinja.pocoo.org) but for more complex web app that require the use of multiple components, React is a better choice. Jinja2 is very intuitive as the main HTML template (most commonly ```layout.html```) is extended by other HTML files with the ```{% extends "layout.html" %}``` tag in the extended HTML file. This allows for the file to provide a block of HTML to the main HTML template to render in the format:
```html
{% block body %}
  <ul>
  {% for user in users %}
    <li><a href="{{ user.url }}">{{ user.username }}</a></li>
  {% endfor %}
  </ul>
{% endblock %}
``` 
The simplicity of this templating engine makes it useful for simple web applications but for more complex web apps it becomes a headache to try to nest blocks together to render a functional webpage. React solves this issue by structuring around modular components that can be imported regardless of what page wants it.
## What is React?
"React is a declarative, efficient, and flexible JavaScript library for building user interfaces". It is a front-end renderer that allows for the developer to painlessly create interactive UIs and makes it easy to design simple views for each state in the application. This declarative framework allows for React to efficiently update and render components based on changes in the data and also make it easier to debug. The framework relies on components that manage their own state and then are composed to make complex UIs. The component logic is written in JavaScript instead of templates so that the data can be easily passed through the app rather than being kept within the DOM. Since React is very flexible, it can be added to existing technology stacks without rewriting much of the existing code.
## Adding React to Project
To add React to the project, we need to add React to our package manager with the command:
```
npm install --save react react-dom
```
This will install React and React DOM which will allow you to use React components as independent pieces and provide DOM-specific methods to use at the top level respectively.
## References
1. [Jinja2](http://jinja.pocoo.org)
2. [React](https://reactjs.org)
3. [React Top-Level API](https://reactjs.org/docs/react-api.html)
4. [ReactDOM](https://reactjs.org/docs/react-dom.html)
5. [What is React?](https://reactjs.org/tutorial/tutorial.html#what-is-react)