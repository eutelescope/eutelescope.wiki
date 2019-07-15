Creating a new docker image:

``` 
 docker build -t NAMEOFBUILD .
 docker images
 docker tag TAG eutelescope/NAMEOFTAG:latest
 docker push eutelescope/NAMEOFTAG:latest
```
Getting a docker image:

`docker run eutelescope/NAMEOFTAG:latest`

Getting a docker image in interactive mode and with mount points:

```
docker run -it \
           --mount type=bind,source=/home/arling/DESYcloud/local/eutelescope/testDocker,target=/output \
           eutelescope/eutel-ubuntu18_new:latest
```



