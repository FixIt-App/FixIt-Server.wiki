# FixIt Environments

FixIt will have two main environments. One for testing (Alpha) and one for production (Prod). This document describes how to deploy and setup a new version in each one.

## Alpha - Deployment

Because Alpha is used for development testing (develop branch), it runs Django in debug mode in order to make the deployments quickly. This means that it doesn't need a static files server (NGINX) and it doesn't use a fully managed RBDMS, it uses SQLite so there is no need to setup a DBServer.

Nevetheless the settings should be updated to make the deployment

### urls.py
This file contains some code that should only be executed in production (has to be fixed in the future as this should be transparent). The developer has to comment/uncomment those lines when needed.

### Gunicorn
Gunicorn is a Python WSGI HTTP Server for UNIX. It's a pre-fork worker model. The Gunicorn server is broadly compatible with various web frameworks, simply implemented, light on server resources, and fairly speedy.  Source: Official Website

### Running the server
Running the server is pretty simple

`git clone <REPO_URL> fixit && cd fixit`

`git checkout develop`

`virtualenv -p python3 venv`

`source venv/bin/activate`

`pip install -r requirements.txt`

`python3 manage.py makemigrations`

`python3 manage.py migrate`

`python3 manage.py collectstatic`

`gunicorn -w 15 -b 0.0.0.0:8000 fixit.wsgi -D --error-logfile server.log`

This last command runs the server with 15 workers on any address port 8000 and sending the log to server.log

### Stopping the server and updating to new version

`pkill gunicorn`

`git pull origin develop`

`source venv/bin/activate`

`pip install -r requirements.txt`

`python3 manage.py makemigrations`

`python3 manage.py migrate`

`gunicorn -w 15 -b 0.0.0.0:8000 fixit.wsgi -D --error-logfile server.log`


## Production

TODO