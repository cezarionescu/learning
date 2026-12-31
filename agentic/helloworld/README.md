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

## HTTPS for other devices (Docker Compose)

Set SITE_ADDRESS to the PC's LAN IP or hostname. In a file named `.env`
in this folder:

    SITE_ADDRESS=192.168.1.50

Then run:

    docker compose up -d --build

Open https://192.168.1.50 from another device on the same network. Ports 80
and 443 must be free and allowed through the PC's firewall.

For a LAN address, Caddy signs the certificate with its own authority, so
devices show a warning until you trust its root certificate. Copy it out:

    docker compose cp proxy:/data/caddy/pki/authorities/local/root.crt .

Install root.crt as a trusted CA on each device. Never share the key next to it
inside the container. A public domain pointing to the PC gets a publicly
trusted certificate automatically.

Stop: `docker compose down`
