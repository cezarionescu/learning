# Hello World site

Requires Docker. From this folder:

    docker build -t helloworld .
    docker run -d --name helloworld --restart unless-stopped -p 127.0.0.1:8080:80 helloworld

Open http://localhost:8080

Stop and remove:

    docker rm -f helloworld

After changing the page, remove the container, then build and run again.

Note: browsers share location only over HTTPS or on localhost. To serve
other devices, put the site behind an HTTPS reverse proxy.
