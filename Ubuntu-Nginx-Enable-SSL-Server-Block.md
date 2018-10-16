*How to enable and use letsencrypt ssl for nginx?*

# Steps #
1. Open terminal
2. Edit domain nginx config file

`cd /etc/nginx/sites-available`

`sudo nano domain`

3. Generate a 4096b key

`openssl dhparam -out /etc/nginx/ssl/dhparam.pem 4096`

4. Enable http to https redirect

* Add the following line
>  
    server {
	    listen 80;
	    listen [::]:80;
	    server_name devops-compucorp.ml www.devops-compucorp.ml;
    	    return 301 https://$server_name$request_uri;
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

	        ssl_protocols TLSv1.2;

                ssl_ciphers AES256+EECDH:AES256+EDH:!aNULL;
	        ssl_prefer_server_ciphers on;

	        ssl_session_timeout 10m;
	        ssl_session_cache shared:SSL:10m;
        	ssl_session_tickets off;

	        ssl_certificate /etc/letsencrypt/live/domain/fullchain.pem;
        	ssl_certificate_key /etc/letsencrypt/live/domain/privkey.pem;

                ssl_ecdh_curve secp384r1;

                ssl_stapling on; 
                ssl_stapling_verify on;

                ssl_dhparam ssl/dhparam.pem;
                
                add_header Strict-Transport-Security "max-age=31536000; includeSubdomains";
                add_header X-Frame-Options DENY;
                add_header X-Content-Type-Options nosniff;

                gzip off;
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
[Lustfield](https://michael.lustfield.net/nginx/getting-a-perfect-ssl-labs-score)

