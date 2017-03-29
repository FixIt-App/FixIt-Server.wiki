To ease development a set of containers have been created that must be started before the application server. Currently FixIt has 4 Docker containers. 

* Postgres
* RabbitMQ
* Gunicorn (In development)
* Nginx (In development)

This containers are located in the containers folder. The first step is to setup the environment variables located in setup-env.sh file. To do this fill in the blank variables in this file and copy and paste the code in your current shell session (the env variables are only visible to the shell's child processes).

The second and last step is very simple, cd into each containers directory and execute the run.sh script.