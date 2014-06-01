Installation of phpdaemon on Ubuntu 13.04 is relatively easy.

1. Install php5:  
`sudo apt-get -V install php5`
2. Install development tools (gcc, make, etc):  
`sudo apt-get -V install build-essential php5-dev php-pear git libevent-dev`
3. Install php5 libraries (using pecl):   
`sudo apt-get -V install php-pear`  
`sudo pecl install http://pecl.php.net/get/eio-1.2.1.tgz` (just hit enter for the single question)  
`sudo pecl install http://pecl.php.net/get/event-1.6.0.tgz`  (answer "no" to "Include libevent OpenSSL support [yes] :"; enter for the other questions)
4. Upgrade pecl extensions in order to meet current requirements:  
`sudo pecl upgrade`  (answer the same as in case of installation)
5. Add the new php extensions to the php5 config:  
Create two new files in the /etc/php5/mods-available directory.  
`sudo touch /etc/php5/mods-available/eio.ini`  
`echo "; priority=20" | sudo tee -a /etc/php5/mods-available/eio.ini`  
`echo "extension=eio.so" | sudo tee -a /etc/php5/mods-available/eio.ini`  
`sudo touch /etc/php5/mods-available/event.ini`  
`echo "; priority=20" | sudo tee -a /etc/php5/mods-available/event.ini`  
`echo "extension=event.so" | sudo tee -a /etc/php5/mods-available/event.ini`  
`sudo php5enmod eio event`  
6. Make a directory to hold the phpdaemon files:  
`sudo mkdir /opt/phpdaemon`
7. Make your user the owner of the phpdaemon direcotry (replace with your actual user and group names):  
`sudo chown [your user]:[your group] /opt/phpdaemon`
8. Copy the phpdaemon files from GitHub:  
`git clone https://github.com/kakserpom/phpdaemon.git /opt/phpdaemon`
9. Copy the Ubuntu init script:  
`sudo cp /opt/phpdaemon/init-scripts/phpd.ubuntu /etc/init.d/phpd`
10. Set appropriate permissions in order to be able to run the script:  
`sudo chmod 775 /etc/init.d/phpd`
11. Create a basic config file (using the template):  
`cp /opt/phpdaemon/conf/phpd.conf.example /opt/phpdaemon/conf/phpd.conf`
12. Create directory to hold logs and the pid file:  
`mkdir /opt/phpdaemon/{run,log}`
13. Modify the config file to set the pidfile and log file locations: 
        Add two lines to the /opt/phpdaemon/conf/phpd.conf file (after the line that says "max-idle     0;"  
        `pidfile         '/opt/phpdaemon/run/phpd.pid';`  
        `logstorage      '/opt/phpdaemon/log/phpdaemon.log';`
14. Start it up!  
`service phpd start` (as long as you do not try to bind to a port under 1024 you can start/stop phpd as a regular user)  
15. Check the log file for any errors:  
`tail -n 150 /opt/phpdaemon/log/phpdaemon.log`