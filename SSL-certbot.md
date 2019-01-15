Obtain letsencrypt ssl certificates using docker without web server
 
```docker run -it --rm --name certbot \
-p 80:80 \
-v "/etc/letsencrypt:/etc/letsencrypt" \
-v "/tmp:/tmp" \
certbot/certbot certonly
--standalone -d example.com```