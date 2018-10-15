*How to install custom error pages for nginx?*
# Info #
This class of status code is intended for situations in which the error seems to have been caused by the client. Except when responding to a HEAD request, the server should include an entity containing an explanation of the error situation, and whether it is a temporary or permanent condition. These status codes are applicable to any request method. User agents should display any included entity to the user.

### Steps
1. Open terminal
2. Create error folder

`mkdir /home/ubuntu/html/domain/ep`

3. Set permissions

`setfacl -d -m -R u::rwx /home/ubuntu/html/domain/ep`

`setfacl -d -m -R g::rx /home/ubuntu/html/domain/ep`

`setfacl -d -m -R o::rx /home/ubuntu/html/domain/ep`

4. Download tar archive from git

`cd /home/ubuntu/html/domain/ep`

`wget https://raw.githubusercontent.com/AndiDittrich/HttpErrorPages/master/dist/pages.tar`

* Unzip

`tar -xvf pages.tar`

* Move in folder ep

`cd /home/ubuntu/html/domain/ep/dist`

`mv * /home/ubuntu/html/domain/ep`

* Delete tar archive

`rm -rf /home/ubuntu/html/domain/ep/dist`

`rm -rf /home/ubuntu/html/domain/ep/pages.tar`

5. Edit nginx domain serverblock

`sudo nano /etc/nginx/sites-available`

6. Add the following

>
    server {
        #...
        #Other configuration
            error_page 400 /ep/HTTP400.html;
            error_page 401 /ep/HTTP401.html;
            error_page 402 /ep/HTTP402.html;
            error_page 403 /ep/HTTP403.html;
            error_page 404 /ep/HTTP404.html;
            error_page 500 /ep/HTTP500.html;
            error_page 501 /ep/HTTP501.html;
            error_page 502 /ep/HTTP502.html;
            error_page 503 /ep/HTTP503.html;

        #...
        #Other configuration
            location /ep/ {
                alias /var/ErrorPages/;
                internal;
            }
        #...
    }
7. Save
8. Restart Nginx

`sudo systemctl restart nginx`

9. Test
![img1](https://i.imgur.com/xjNkfJK.png)
***
Sources:

[Wikipedia](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes)
[GitHub](https://github.com/AndiDittrich/HttpErrorPages)