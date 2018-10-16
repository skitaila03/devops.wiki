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

6. Edit /etc/vsftpd.conf

* Add the following on bottom

> 
    pasv_enable=YES
    pasv_addr_resolve=YES
    pasv_min_port=40000
    pasv_max_port=50000

    user_sub_token=ubuntu
    local_root=/home/ubuntu/html/domain

    userlist_enable=YES
    userlist_file=/etc/vsftpd.userlist
    userlist_deny=NO

    file_open_mode=644

* Uncomment the following

>

    write_enable=YES
    local_umask=022
    anon_upload_enable=YES
    anon_mkdir_write_enable=YES
    use_localtime=YES
    xferlog_enable=YES
    connect_from_port_20=YES
    ascii_upload_enable=YES
    ascii_download_enable=YES
    ftpd_banner=Welcome to Domain FTP HTML.
    chroot_local_user=YES
    allow_writeable_chroot=YES
    ls_recurse_enable=YES
    utf8_filesystem=YES

6. Add ubuntu to the userlist

`echo "ubuntu" | sudo tee -a /etc/vsftpd.userlist`

6. Restart vsftpd

`sudo systemctl restart vsftpd`

***
Sources:

[DigitalOcean](https://www.digitalocean.com/community/tutorials/how-to-set-up-vsftpd-for-a-user-s-directory-on-ubuntu-16-04)

