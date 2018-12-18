Welcome to the Flask-React wiki!
## Enable debug mode
$ export Flask_DEBUG=1
$ flask run

## Docker command
### Build the image:
$ docker-compose -f docker-compose-dev.yml build
### Run in background:
$ docker-compose -f docker-compose-dev.yml up -d
### Stop & Remove all docker containers
docker stop $(docker ps -a -q) && docker rm $(docker ps -a -q)