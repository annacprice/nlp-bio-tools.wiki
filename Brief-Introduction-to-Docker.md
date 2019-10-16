Docker is a container engine which can be used to deploy software packages in a lightweight, standalone, reproducible environment. Using containers, software is packaged with its dependencies and is isolated from the host machine. This ensures software runs uniformly regardless of infrastructure.

You can find a list of useful Docker commands in the [Docker cheatsheet](https://github.com/annacprice/nlp-bio-tools/wiki/Docker-Cheat-Sheet) 

## Useful Definitions

### Dockerfile ###
A Dockerfile is text file which provides instructions to Docker on how to build a Docker image.

### Images ###
Images act as a snapshot of a container that Docker can build upon. They contain the software and its dependencies.

### Containers ###
At runtime images become containers. The software is run in a container.

### Volumes ###
Volumes are used to mount data so it can be accessed by a container. More information on volumes can be found at [Docker Volumes](https://github.com/annacprice/nlp-bio-tools/wiki/Docker-Volumes).
