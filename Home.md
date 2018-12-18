Welcome to the Flask-React wiki!
## Enable debug mode
export Flask_DEBUG=1
flask run

## Docker command
### Build the image:
docker-compose -f docker-compose-dev.yml build
### Run in background:
docker-compose -f docker-compose-dev.yml up -d
### See all running containers
docker ps -a
### Stop & Remove all docker containers
docker stop $(docker ps -aq) && docker rm $(docker ps -aq)