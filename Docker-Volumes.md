Volumes are used to manage data in Docker. By default the data in a container will not persist when the container is destroyed. As such we store our input and output files for the containerized software in a directory on the host machine (i.e. your computer), which we attach as a volume. So even when the container is stopped the files will persist.

We can attach a host volume to any directory in the container using the -v flag. Note that when attaching a volume you must provide Docker with the absolute (full) path.
```
docker run -v /path/to/volume/on/host:/path/to/directory/in/container imagename
```
This will attach any files in the volume to the container, but any output files produced by the containerized software will not be saved to the host machine when using this method. 

To automatically save any output files produced by the containerized software to the host machine, we have to specifically use the /data directory in the container. As well as attaching any input files to the container, when using the /data directory any files which are saved by the containerized software to this directory will also be automatically saved to the volume on the host machine. So to use the /data directory
```
docker run -v /path/to/volume/on/host:/data imagename
```
This command will also create the /data directory in the container if it does not already exist.