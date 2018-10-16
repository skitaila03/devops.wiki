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
	        listen 443 ssl http2;
	        listen [::]:443 ssl http2;

	        ssl on;

	        ssl_protocols TLSv1 TLSv1.1 TLSv1.2;

	        ssl_ciphers 'ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-AES256-GCM-SHA384:DHE-RSA-AES128-GCM-SHA256:DHE-DSS-AES128-GCM-SHA256:kEDH+AESGCM:ECDHE-RSA-AES128-SHA256:ECDHE-ECDSA-AES128-SHA256:ECDHE-RSA-AES128-SHA:ECDHE-ECDSA-AES128-SHA:ECDHE-RSA-AES256-SHA384:ECDHE-ECDSA-AES256-SHA384:ECDHE-RSA-AES256-SHA:ECDHE-ECDSA-AES256-SHA:DHE-RSA-AES128-SHA256:DHE-RSA-AES128-SHA:DHE-DSS-AES128-SHA256:DHE-RSA-AES256-SHA256:DHE-DSS-AES256-SHA:DHE-RSA-AES256-SHA:!aNULL:!eNULL:!EXPORT:!DES:!RC4:!3DES:!MD5:!PSK'; 
	        ssl_prefer_server_ciphers on;

	        ssl_session_timeout 1d;
	        ssl_session_cache shared:SSL:20m;
	        ssl_session_tickets off;

	        ssl_certificate /etc/letsencrypt/live/devops-compucorp.ml/fullchain.pem;
	        ssl_certificate_key /etc/letsencrypt/live/devops-compucorp.ml/privkey.pem;

        ssl_stapling on; 
        ssl_stapling_verify on;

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


