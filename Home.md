## Create image and run the image in a container
Build with docker: `docker build -t dataaccess-osdevgrp`<br>
Run with docker: `docker run -p 7000:7000 -v [Source path]:C:\Temp -it dataaccess-osdevgrp`<br>
Build and run with docker-compose: `docker-compose up --build`

## Tag image and upload to Docker Hub
Tag image with: `docker tag [Image ID] mrgottham/osdevgrp:dataaccess`<br>
Push image with: `docker push mrgottham/osdevgrp:dataaccess`
