*How to enable and use letsencrypt ssl for nginx?*

# Steps #
1. Open terminal
2. Edit domain nginx config file

`cd /etc/nginx/sites-available`

`sudo nano domain`

3. Enable http to https redirect

* Add the following line
>  
    server {
           listen 80;
           rewrite ^ https://$host$request_uri? permanent;
    }

4. Enable https and link ssl certs
* Edit the server block
>
    server {
            #...
            #Other configuration
            #...


            #HTTP/2 allows browsers to request files in parallel, greatly improving the speed of delivery. 
	        listen 443 http2; 
	        listen [::]:443 http2;

	        ssl on;
	        ssl_protocols TLSv1 TLSv1.1 TLSv1.2;
	        ssl_ciphers EECDH+CHACHA20:EECDH+AES128:RSA+AES128:EECDH+AES256:RSA+AES256:!MD5;
	        ssl_prefer_server_ciphers on;
	        ssl_certificate /etc/letsencrypt/live/domain/fullchain.pem;
	        ssl_certificate_key /etc/letsencrypt/live/domain/privkey.pem;

            #...
            #Other configuration
            #...
    }

5. Save
6. Restart nginx

`sudo systemctl restart nginx`

7. Try your domain on [www.ssllabs.com](ssllabs)

![img1](https://i.imgur.com/npETZGJ.png)

***
Sources:

[Medium](https://en.wikipedia.org/wiki/Nginxhttps://medium.com/@jgefroh/a-guide-to-using-nginx-for-static-websites-d96a9d034940)


