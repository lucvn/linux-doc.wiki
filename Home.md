install ubuntu 14 (LTS)
-----------------------
.. code-block:: bash
    sudo nano /etc/network/interfaces

iface eth0 inet static
address 192.168.0.8
netmask 255.255.255.0
network 192.168.0.0
broadcast 192.168.0.255
gateway 192.168.0.1
dns-nameservers 192.168.0.1

sudo ifdown eth0 && sudo ifup eth0

sudo nano /etc/hosts
sudo nano /etc/hostname
sudo service hostname restart
sudo hostname
sudo hostname -f


==============================================================================================================


sudo apt-get update
sudo apt-get upgrade
# lsb_release -a
sudo reboot


==============================================================================================================


sudo apt-get install openssh-server
sudo nano /etc/ssh/sshd_config
edit >>>>>>>>>
Port 5022
PermitRootLogin no
ChallengeResponseAuthentication no

KerberosAuthentication no
PasswordAuthentication yes
PubkeyAuthentication yes

append >>>>>>>>>
MaxAuthTries 2
UseDNS no
GSSAPIAuthentication no
RSAAuthentication no
RhostsRSAAuthentication no
<<<<<<<<<
sudo service ssh restart


==============================================================================================================


# LOGIN WITH PUTTY

sudo nano /etc/sudoers.d/vexxx
>>>>>>>>>
vexxx ALL=(ALL) NOPASSWD: ALL
<<<<<<<<<

sudo dpkg-reconfigure dash
<--- No

# stop
sudo service apparmor stop
# remove from startup
sudo update-rc.d -f apparmor remove 
# uninstall
sudo apt-get remove apparmor apparmor-utils


sudo apt-get install ntp ntpdate


==============================================================================================================


sudo apt-get install mysql-server-5.6
sudo mysql_secure_installation

sudo nano /etc/mysql/conf.d/dev.cnf
>>>>>>>>>
[mysqld]

#The server's default character set.
character-set-server=utf8

#The server's default collation.
collation-server=utf8_general_ci

# Change default port
port=5306

# Disable DNS lookup
skip-name-resolve
<<<<<<<<<
sudo service mysql restart
#sudo netstat -tapln


==============================================================================================================


sudo apt-get install apache2
sudo nano /etc/apache2/sites-available/dev.conf
>>>>>>>>>
ServerName dev

<VirtualHost *:80>
	ServerAdmin webmaster@localhost
	DocumentRoot /var/www/vhosts/dev/web
	ErrorLog ${APACHE_LOG_DIR}/dev-error.log
	CustomLog ${APACHE_LOG_DIR}/dev-access.log combined
</VirtualHost>

<Directory "/var/www/vhosts/dev/web">

	Options FollowSymlinks
	AllowOverride None
	Require all granted

	DirectoryIndex app.php

	<IfModule mod_negotiation.c>
		Options -MultiViews
	</IfModule>

	<IfModule mod_rewrite.c>
		RewriteEngine On

		RewriteCond %{REQUEST_URI}::$1 ^(/.+)/(.*)::\2$
		RewriteRule ^(.*) - [E=BASE:%1]

		RewriteCond %{HTTP:Authorization} .
		RewriteRule ^ - [E=HTTP_AUTHORIZATION:%{HTTP:Authorization}]

		RewriteCond %{ENV:REDIRECT_STATUS} ^$
		RewriteRule ^app\.php(?:/(.*)|$) %{ENV:BASE}/$1 [R=301,L]

		RewriteCond %{REQUEST_FILENAME} -f
		RewriteRule ^ - [L]

		RewriteRule ^ %{ENV:BASE}/app.php [L]
	</IfModule>

	<IfModule !mod_rewrite.c>
		<IfModule mod_alias.c>
			RedirectMatch 302 ^/$ /app.php/
		</IfModule>
	</IfModule>
   
</Directory>
<<<<<<<<<
sudo a2ensite dev
sudo a2dissite 000-default
sudo service apache2 restart
#sudo nano /etc/apache2/apache2.conf


==============================================================================================================


sudo apt-get install libapache2-mod-php5 php5 php5-mysql php5-imap php5-intl php5-mcrypt php5-xdebug php5-apcu php5-curl
sudo php5enmod mcrypt

sudo nano /etc/php5/mods-available/dev.ini
>>>>>>>>>
; DEV configuration
; priority=40

session.name = __utnd
date.timezone = Europe/Bucharest

short_open_tag = Off
magic_quotes_gpc = Off
register_globals = Off
session.autostart = Off

expose_php = Off

max_execution_time = 30
max_input_time = 30

xdebug.max_nesting_level = 250
<<<<<<<<<
sudo php5enmod dev

sudo nano /etc/php5/mods-available/apcu.ini
append >>>>>>>>>
apc.enabled=1
apc.enable_cli=0
apc.shm_size = 32M
apc.enable_opcode_cache=0
<<<<<<<<<

sudo nano /etc/php5/mods-available/opcache.ini
append >>>>>>>>>
opcache.memory_consumption=512
opcache.max_accelerated_files=50000
<<<<<<<<<

sudo service apache2 restart


==============================================================================================================


sudo ufw enable
sudo ufw allow 5022
sudo ufw default deny

// HTTP ports
sudo ufw allow 80 && sudo ufw allow 8080 && sudo ufw allow 443

// MySQL ports
sudo ufw allow 5306

// Email ports
sudo ufw allow 465 && sudo ufw allow 25 && sudo ufw allow 587 && sudo ufw allow 143 && sudo ufw allow 993 && sudo ufw allow 110 && sudo ufw allow 995


==============================================================================================================


curl -sS https://getcomposer.org/installer | sudo php -- --install-dir=/usr/local/bin --filename=composer


==============================================================================================================


# Install and configure git
sudo apt-get install git

sudo adduser git
sudo passwd git

su git
cd
mkdir .ssh
touch .ssh/authorized_keys
chmod 700 .ssh
chmod 640 .ssh/authorized_keys

exit


==============================================================================================================


# Client Side
ssh-keygen -t rsa -C "lucianvoinea@ymail.com"
cat ~/.ssh/id_rsa.pub | ssh -p 5022 git@192.168.0.8 'cat >> .ssh/authorized_keys'


==============================================================================================================


# Server Side
# Remove git password and shell
sudo passwd -d git

sudo nano /etc/passwd
append >>>>>>>>>
git:x:1001:1001:,,,:/home/git:/usr/bin/git-shell
<<<<<<<<<


==============================================================================================================


sudo apt-get install acl

sudo mkdir /var/www/vhosts
sudo mkdir /var/www/vhosts/dev
sudo setfacl -R -m u:git:rwX -m u:root:rwX /var/www/vhosts/dev
sudo setfacl -dR -m u:git:rwX -m u:root:rwX /var/www/vhosts/dev

sudo mkdir /var/git
sudo mkdir /var/git/vhosts
sudo mkdir /var/git/vhosts/dev
sudo setfacl -R -m u:git:rwX -m u:root:rwX /var/git/vhosts/dev
sudo setfacl -dR -m u:git:rwX -m u:root:rwX /var/git/vhosts/dev

cd /var/git/vhosts/dev

sudo git init --bare

sudo nano hooks/post-receive
>>>>>>>>>
#!/bin/sh
GIT_WORK_TREE=/var/www/vhosts/dev git checkout -f
<<<<<<<<<
sudo chmod +x hooks/post-receive


==============================================================================================================


# Client Side
# Install PHP
# Run laters installer then replace the folder with latest source
# extension_dir = "ext"
# extension=php_pdo_sqlite.dll
# extension=php_curl.dll
# extension=php_openssl.dll
# date.timezone = Europe/Bucharest
# Install VC11 http://www.microsoft.com/en-us/download/details.aspx?id=30679


==============================================================================================================


# Client Side
mkdir /c/ProgramData/Symfony
mkdir /c/ProgramData/Symfony/bin
php -r "readfile('http://symfony.com/installer');" > /c/ProgramData/Symfony/bin/symfony
# append to Path ;C:\ProgramData\Symfony\bin


==============================================================================================================


# Client Side
cd /d/_WORK/projects
# symfony demo dev
symfony new dev 2.7.2

cd /d/_WORK/projects/dev
composer update --prefer-source


==============================================================================================================


# Client Side
~/.ssh/config
>>>>>>>>>
Host 192.168.0.8
    Port 5022
<<<<<<<<<

git clone git@192.168.0.8:/var/git/vhosts/dev /d/_WORK/projects/tmp

mv /d/_WORK/projects/tmp/.git /d/_WORK/projects/dev
rm -Rf /d/_WORK/projects/tmp


==============================================================================================================


# Client Side
# Create PhpStorm project from source
# Install and activate symfony and annotation plugin 
.gitignore
append >>>>>>>>>
/.idea/
/composer.lock
<<<<<<<<<

# add, commit, push


==============================================================================================================


# Server side
cd /var/www/vhosts/dev
sudo setfacl -R -m u:"www-data":rwX app/cache app/logs
sudo setfacl -dR -m u:"www-data":rwX app/cache app/logs

sudo composer update --prefer-source


==============================================================================================================