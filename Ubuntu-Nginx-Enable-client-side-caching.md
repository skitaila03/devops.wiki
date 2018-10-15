*How to enable client-side caching*
# Info #
Some files don’t ever change, or change rarely, so there’s no need to have users re-download the latest version. You can set cache control headers to provide hints to browsers to let them know what files they shouldn’t request again.

### Steps
1. Open terminal
2. Edit Nginx Domain Server Block

`sudo nano /etc/nginx/sites-available/domain`

3. Add the following
>
    server {
       #...
       #Other configuration

       location ~* \.(?:jpg|jpeg|gif|png|ico|cur|gz|svg|mp4|ogg|ogv|webm|htc)$ {
		access_log off;
		add_header Cache-Control "max-age=2592000";		
		expires 30d;
	}

       location ~* \.(css|js)$ {
		add_header Cache-Control "max-age=31536000";
		access_log off;
		expires 7d;
	}

       #...
       #Other configuration#
    }

4. Save
5. Restart nginx

`sudo systemctl restart nginx`

***
Sources:

[Medium](https://medium.com/@jgefroh/a-guide-to-using-nginx-for-static-websites-d96a9d034940)
[Medium](https://medium.com/@jasonrigden/how-to-host-a-static-website-with-nginx-8b2dd0c5b301)
