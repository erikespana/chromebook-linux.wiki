If you haven't installed Apache and PHP, read that first.

## Download PHP script

Which folder?

## Run from command line

`php /var/www/html/phpinfo.php`

## Run Fetch from web server

`curl http://localhost/phpinfo.php`

(this assumes the web server is configured to run PHP scripts)

## PHPinfo

If you are only interested in the output of phpinfo() you can see the same information from the command line with:

`php -i`

This prints it in a console-friendly format, rather than in styled HTML as phpinfo() displays.

## Apache

To start Apache 2, run:

`$ sudo service apache2 start`

To restart Apache 2, run:

`$ sudo service apache2 restart`

To stop Apache 2, run:

`$ sudo service apache2 stop`

To gracefully reload Apache 2, run:

`$ sudo service apache2 reload`