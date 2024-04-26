# Setup Instructions

## 0. Prerequisites
### Software
- Linux (AMD64) based operating system
- Ensure Docker and Docker Compose are installed on your system. If not, follow the installation guides for [Docker](https://docs.docker.com/get-docker/) and [Docker Compose](https://docs.docker.com/compose/install/).
- Ensure you have the necessary permissions to run Docker and Docker Compose.
### Hardware (minimum)
- 16 GB RAM
- 50 GB free storage space (for images and run/result data)
 

## 1. docker-compose.yml file

- Create a new Docker Compose file (`docker-compose.yml`).
- Copy the following content into your `docker-compose.yml` file:  

  ```
  services:
    redis:
      image: redis
      restart: unless-stopped
      environment:
      # increased pubsub buffer to prevent error "[...] scheduled to be closed ASAP for overcoming of output buffer limits"
        - REDIS_ARGS="--client-output-buffer-limit pubsub 64mb 32mb 120"

    web:
      image: ghcr.io/glopix/abcd/abcd-frontend
      restart: unless-stopped
      depends_on:
        - redis
      volumes:
      # data directory
        - ./data/:/app/data/
      ports:
        - 5000:5000

    celery:
      image: ghcr.io/glopix/abcd/abcd-backend
      restart: unless-stopped
      depends_on:
        - redis
      environment:
        CONTAINER_REGISTRY_URL: ghcr.io
        # registry url with repo
        CONTAINER_REGISTRY_REPOSITORY: ghcr.io/glopix/abcd-images
        # run pull for all images of clone detector tools and benchmarks at startup? (default: true)
        UPDATE_IMAGES_ON_STARTUP: True

        # push new images ( created via 'add new Tool' web page) to the container registry?
        PUSH_CREATED_IMAGES_TO_CONTAINER_REGISTRY: True
      env_file:
        # container registry credentials
        - .env
      volumes:
      # data directory
        - ./data/:/app/data/
        - /var/run/docker.sock:/var/run/docker.sock

      # give celery more time to abort the running task and remove the running containers at shutdown
      stop_grace_period: 30s


  volumes:
    cloneDetection-data:
  ```

## 2. Environment Variables (optional, only required if you want to upload new clone detector images to a registry)
- Create a '.env' file for environment variables. This file contains sensitive information: the container registry credentials
- This file needs to contain the following keys:  
  ```
  # login credentials for the container registry, where the container images are/will be stored
  CONTAINER_REGISTRY_LOGIN_USERNAME: myUsername 
  CONTAINER_REGISTRY_LOGIN_PASSWORD_TOKEN: xxxxxxxxXXXXXXXXXxxxx
  ```

## 3. Starting the Services
- Open a terminal and navigate to the directory containing your `docker-compose.yml`.
- Run the following command to start the services:  

  ```
  docker-compose up
  ```
- Wait a few seconds to check for errors.  
If no errors are displayed, you can stop the service with 'Ctrl+C' and restart it in the background with the following command:  
  ```
  docker-compose up -d
  ```
  This runs the services in detached mode, allowing them to run in the background.

## 4. Access the Web Platform
Once the services are running, you can access the web platform via your server's/computer's IP address and port 5000:  
    
```
http://<IP>:5000
```  

For example, if your server's IP address is 192.168.1.10, you can access the platform via http://192.168.1.10:5000.
  
(The port can be changed by modifing the `ports` value of the `web` service)

## Further optional steps
### Use a Reverse Proxy
Consider using a reverse proxy like NGINX, Caddy or Traefik to improve security and scalability.
It allows you to expose the application on standard HTTP/HTTPS ports (like 80 and 443).  
However, please note that the platform is not intended to be publicly accessible (via the internet). Without authentication, anyone could abuse your resources (computing resources, storage).

