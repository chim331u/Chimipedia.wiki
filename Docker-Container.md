# Docker Container & Commands

## TIPS&TRICKS

* The configuration file uses JSON formatting, and properties: By default, configuration file is stored in `~/.docker/config.json `
* Use the **pwd** command to write to standard output the full path name of your current directory (from the /(root) directory).

## Some useful Docker Commands

### #Create a Docker Image
`docker build -t <image-name>:<tag> . ` 

#-t = Tag / . = Dockerfile in current dir -  docker build -t YOUR_DOCKER_USERNAME/concepts-build-image-demo .

### #show list of Docker Images
`docker images` #-la = list all
### #remove the Docker Image by its id
`docker rmi <image-id>`
### #create and start a Docker container from a Docker Image
`docker run -p [external port]:[internal port] --name <my-container> <image-name>:<tag>`
### #show list of running Docker containers
`docker ps`
### #start a docker container by its id
`docker start <docker-id>`
### #stop a docker container by its id
`docker stop <docker-id>`

### #History
`docker image history mobywhale/concepts-build-image-demo`

### #Publishing images
Once you have an image built and tagged, you're ready to push it to a registry. To do so, use the [docker push]

`docker login -u "my-username" -p "my-password" docker.io`

`docker tag "image_name" "my-username"/"image_name":latest`

`docker push "my-username"/"image_name":latest`