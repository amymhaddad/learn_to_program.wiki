# Debugging in Flask
-Put print statement in each file to see if each file is being hit

On command line:
`ps aux | grep flask `
---> To see what’s being run and kill the number if necessary

# Web Forms
Templates represent information to users, Web forms allow user to provide information to the application.

Install `Flask-WTF extension` (pip install flask-wtf). To use this extention, the flask application instance  needs to be configured with a secret key. This key is used for a number of things related to security. This excention will protect web forms from a common attack. 
* Configuration variables in a flask applciation can be defined in app.config using a dictionary syntax

`from flask import Flask `
`app = Flask(__name__)`

`app.config["SECRET_KEY"] = "you-will-never-guess"`

`from forms import routes`

Put app.config in its own module, outside of the application package.