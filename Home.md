## Create image and run the image in a container
Build with docker: `docker build -t dataaccess-osdevgrp`<br>
Run with docker: `docker run -p 7000:7000 -d -v [Source path]:C:\Data -it dataaccess-osdevgrp`<br>
Build and run with docker-compose: `docker-compose up --build -d`

## Tag image and upload to a container registry:
Tag image with: `docker tag [Image ID] [Container Registry]/[Image ID]`<br>
Push image with: `docker push [Container Registry]/[Image ID]`