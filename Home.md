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
### check postgres sql 
docker exec -ti $(docker ps -aqf "name=users-db") psql -U postgres
### connect to db name users-db
\c users_dev
\dt

## Rebuild image 
$ docker-compose -f docker-compose-dev.yml up -d --build
### test
$ docker-compose -f docker-compose-dev.yml \
run users python manage.py test