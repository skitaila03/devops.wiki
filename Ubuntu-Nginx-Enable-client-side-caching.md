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

       location ~* \.(jpg|jpeg|png|gif|ico)$ {
           expires 30d;
        }
        location ~* \.(css|js)$ {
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
