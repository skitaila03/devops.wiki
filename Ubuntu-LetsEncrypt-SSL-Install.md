*How to add letsencrypt ssl to the domain?*

# Info #
**Let's Encrypt** is a certificate authority that provides X.509 certificates for Transport Layer Security (TLS) encryption at no charge. The certificate is valid for 90 days, during which renewal can take place at anytime. The offer is accompanied by an automated process designed to overcome manual creation, validation, signing, installation, and renewal of certificates for secure websites. It launched on April 12, 2016.

### Steps
1. Open terminal
2. Install software-properties-common

`sudo apt-get install software-properties-common`

3. Add letsencrypt repo

`sudo add-apt-repository ppa:certbot/certbot`

4. Update packages

`sudo apt-get update`

5. Install python-certbot-nginx

`sudo apt-get install python-certbot-nginx`

6. Generate ssl certificate for nginx ( you'l have to run it twice to generate it for domain and www.domain )

`sudo certbot --nginx certonly`

7. Path to ssl .pem

`/etc/letsencrypt/live/domain`

`/etc/letsencrypt/live/www.domain`

8. Enable auto-renewal for certificates

* Open Crontab

`sudo crontab -e`

* Add the following line

`0 10 * * * certbot renew --post-hook "systemctl reload nginx"`

9. Done


***
Sources:

[Wikipedia](https://en.wikipedia.org/wiki/Let%27s_Encrypt)

[Medium](https://medium.com/@jgefroh/a-guide-to-using-nginx-for-static-websites-d96a9d034940)