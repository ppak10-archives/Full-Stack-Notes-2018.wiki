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

## References
1. [Jinja2](http://jinja.pocoo.org)