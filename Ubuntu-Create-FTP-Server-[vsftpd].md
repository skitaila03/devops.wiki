# Info #
**FTP**, short for File Transfer Protocol, is a network protocol that was once widely used for moving files between a client and server. It has since been replaced by faster, more secure, and more convenient ways of delivering files. Many casual Internet users expect to download directly from their web browser with https, and command-line users are more likely to use secure protocols such as the scp or sFTP.

### Steps
1. Open terminal
2. Update local package index 

`sudo apt-get update`

3. Install vsftpd via apt-get

`sudo apt-get install vsftpd`

4. Backup original conf file

`sudo cp /etc/vsftpd.conf /etc/vsftpd.conf.orig`

5. Enable ports in ufw

`sudo ufw allow 20/tcp`

`sudo ufw allow 21/tcp`

`sudo ufw allow 990/tcp`

`sudo ufw allow 40000:50000/tcp`

***
Sources:

[DigitalOcean](https://www.digitalocean.com/community/tutorials/how-to-set-up-vsftpd-for-a-user-s-directory-on-ubuntu-16-04)

