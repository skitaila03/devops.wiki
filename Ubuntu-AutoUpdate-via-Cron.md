*How to autoupdate linux server with crontab?*
# Info #
Cron is a Unix, solaris, Linux utility that allows tasks to be automatically run in the background at regular intervals by a the cron daemon. 

### Steps
1. Open terminal
2. Open crontab

`sudo crontab -e`

3. Add the following line:

`0 12 * * * root /usr/bin/apt-get upgrade -q -y > /dev/null 2>&1`

 * We are gonna update at hour 12:00 everyday without logs

>
     > is for redirect
     /dev/null is a black hole where any data sent, will be discarded
     2 is the file descriptor for Standard Error
     > is for redirect
     & is the symbol for file descriptor (without it, the following 1 would be considered a filename)
     1 is the file descriptor for Standard Out

>
     *     *     *   *    *        command to be executed
     -     -     -   -    -
     |     |     |   |    |
     |     |     |   |    +----- day of week (0 - 6) (Sunday=0)
     |     |     |   +------- month (1 - 12)
     |     |     +--------- day of        month (1 - 31)
     |     +----------- hour (0 - 23)
     +------------- min (0 - 59)

4. Save

***
Sources:

[AdminChoice](http://www.adminschoice.com/crontab-quick-reference)

[StackExchange](https://unix.stackexchange.com/questions/163352/what-does-dev-null-21-mean-in-this-article-of-crontab-basics)