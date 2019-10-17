## Working with Docker Hub ##

Search Docker Hub for images
```
docker search searchterm
```
Download an image from Docker Hub
```
docker pull user/image
```

## Finding Image and Container Information ##
List all running containers
```
docker ps
```
List all containers and their status
```
docker ps -a
```
List all downloaded images
```
docker images
```

## Working with Images and Containers ##
Build an image from a Dockerfile
```
docker build -t imagename /path/to/Dockerfile
```
Run an image, creating a container
```
docker run user/image
```
Run an image, while attaching a volume
```
docker run -v absolute/path/to/files:/data user/image
```
Run an image with an interactive terminal
```
docker run -it user/image
```
Run an image, and delete the container once it's stopped running
```
docker run --rm user/image
```
Start/stop a container
```
docker start/stop containerid
```

## Deleting Images and Containers ##
Delete a container
```
docker rm -f containerid
```

Delete an image
```
docker rmi imagename
```

Stop and delete all containers
```
docker stop $(docker ps -aq)
docker rm $(docker ps -aq)
```
 

