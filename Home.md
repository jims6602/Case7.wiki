Welcome to the Case7 wiki!
# Step 1: Building an image
**Sytax:** 
```
docker build -t <image-name> <location of dockerfile>
```
**Example:**

```
$ cd /Case7

$ docker build -t my-spring-mvc  .
``` 


# Step 2: List all the images
**Sytax:** 
```
docker images
```

 **Example:**

```
$ docker images
REPOSITORY          TAG                 IMAGE ID            CREATED              SIZE
my-spring-mvc       latest              f7d7e078074c        About a minute ago   463MB
tomcat              8.5                 6759d91a032b        4 days ago           463MB
```



# Step 3: Run a container from the image with a volume mount
Container volume is the logs directory for example or war directory

**Sytax:**  
```  
docker run -itd  -p <host-port>:<container-port> -v <host-volume-absolute-path>:<container-volume-path>  --name=<container-name> <image-id>
``` 

 **Example:**

```
$ docker run -itd  -p 4444:8080  -v /Case7/logs:/usr/local/tomcat/logs -v /Case7/Hello-World-Spring-MVC/target:/usr/local/tomcat/webapps --name="my-spring-mvc-container" my-spring-mvc

```

# Step 4: Login the webpage    
 
![Webpage](https://github.com/jims6602/ImageForWiki/blob/main/DockerExamples/Case7/Webpage.png) 
