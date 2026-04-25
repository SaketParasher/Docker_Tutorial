# DOCKER VOLUMES AND BIND MOUNTS 

## Build the Image with tag volumes:1.0 

`docker build -t volumes:1.0 .`

## Run/Start the Container based on volumes:1.0 image
* --rm flag will remove the container when stopped
* --name flag is used to give the container a name
* -p 3000:80 will expose port 80 from container to port 3000 of Host machine

`docker run --name feedbck-app -p 3000:80 --rm volumes:1.0 `

once the container is stopped and restarted then the application data persisted. But if the container is removed or a new container is created based on the same image then the data in app is lost.

> Volumes are folders on your host machine hard drive which are mounted(mapped, available) into containers
> Volumes persists if a container shuts down and restarts. A container can write data into a volume and read data from it.

1. Anonymous Volumes :- you just apecify the path within your container whose data you want to persist in Dockerfile using `VOLUME ["/app/feedback"]` in our case. Since it is anonymous volume we don't need to specify the path of the host machine folder where data will be stored in host machine. when container is up and running you can run `docker volume ls` to get the volumes. But as soon as the container is removed the volume is also removed and the data is also gone.

2. Named Volumes :- can not be created from Dockerfile instructions. named volumes can be created using -v flag which starting the conatiner. Named volumes needs a name that is mapped with a file path within the container file system. Named volumes does persists container restart and removal.
`docker run -d -p 3000:80 --name feedback-app --rm -v feedback:/app/feedback volumes:1.0`.
#### -v flag is used to mention the named volume named "feedback" that is mapped to /app/feedback path within the conatiner file system. Even when container is stopped and removed running `docker volume ls` will show the feedback volume. 