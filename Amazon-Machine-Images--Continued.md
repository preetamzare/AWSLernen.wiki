Commands used in the lesson and their explanations

`sudo yum install -y mariadb-server httpd wget`

* httpd refers to apache server
* wget is required to download file or installable in windows world. we are using wget to download latest wordpress file
* mariadb-server to install database

`sudo amazon-linux-extras install -y lamp-mariadb10.2-php7.2 php7.`

Amazon Linux Extras repositories to get the latest versions of the LAMP MariaDB and PHP packages for Amazon Linux 2.



`sudo wget http://wordpress.org/latest.tar.gz -P /var/www/html`
* As mentioned, the use of wget




Reference:

* https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-lamp-amazon-linux-2.html
* https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/hosting-wordpress.html
