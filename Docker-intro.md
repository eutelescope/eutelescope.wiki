Creating a new docker image:

``` 
 docker build -t NAMEOFBUILD .
 docker images
 docker tag TAG eutelescope/NAMEOFTAG:latest
 docker push eutelescope/NAMEOFTAG:latest
```
Getting a docker image:

`docker run -t eutelescope/NAMEOFTAG:latest`



