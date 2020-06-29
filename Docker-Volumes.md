Volumes are used to manage data in Docker. By default the data in a container will not persist when the container is destroyed. As such we store our input and output files for the containerized software in a directory on the host machine (i.e. your computer), which we attach as a volume. So even when the container is stopped the files will persist.

We can attach a host volume to any directory in the container using the -v flag. Note that when attaching a volume you must provide Docker with the absolute (full) path.
```
docker run -v /path/to/volume/on/host:/path/to/directory/in/container imagename
```

To automatically save any output files produced by the nlp-bio-tools to the host machine, we have to specifically use the /data directory in the container. So to use the /data directory
```
docker run -v /path/on/host/data:/data imagename
```