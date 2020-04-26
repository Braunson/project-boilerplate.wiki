## Setting up PMA on a server

### HTTP Auth

1. Generate a username and password for HTTP auth on say http://www.htaccesstools.com/htpasswd-generator/
2. Create a folder in `~/` and label it something like `.authpw` and create a file in the folder called something like `authbasic_pma_mysql`
3. Paste the generated username and password from step #1 in here and save.

If you want to generate a large random unique password, check this site out https://passwordsgenerator.net


### Install PHPMyAdmin

1. Run this command in `~/`
   ```
   git clone --depth=1 --branch=STABLE git://github.com/phpmyadmin/phpmyadmin.git
   ```
2. Then `cd` into the `phpmyadmin` folder and run `composer install`


### Nginx Config

1. Edit the Nginx config for the server and add these lines in, you'll need to adjust paths etc accordingly.
   ```
   # Braunson Yager added 12/19/2018
    location /pma {
        alias /home/forge/phpmyadmin;
        index index.php;
        auth_basic "Login";
        auth_basic_user_file /home/forge/.authpw/authbasic_pma_mysql;
    }
    location ~ ^/pma/(.*\.(js|css|gif|jpg|png))$ {
        alias /home/forge/phpmyadmin/$1;
    }
    location ~ ^/pma(.+\.php)$ {
        alias /home/forge/phpmyadmin$1;
        fastcgi_split_path_info ^(.+\.php)(/.+)$;
        fastcgi_pass unix:/var/run/php/php7.2-fpm.sock;
        fastcgi_index index.php;
        include fastcgi_params;
        
        charset utf8;
        fastcgi_param DOCUMENT_ROOT /home/forge/phpmyadmin;
    }
    # END Braunson Yager's Changes
   ```
2. Restart Nginx

Note: You can change `/pma` to whatever path you want PHPMyAdmin to be accessible on the frontend server.

### Updating the PMA config

1. `cd` into `~/phpmyadmin` and run `cp config.sample.inc.php config.inc.php` and edit the file with your favorite editor
2. Generate a blowfish secret from here http://www.passwordtool.hu/blowfish-password-hash-generator and paste it in the appropriate variable section in the config file
3. Update the server host to whatever host you want to point to.


### Bonus: Auto-updating PMA

1. Create a `sh` file somewhere and put this in there..
   ```
   #!/bin/bash
   cd /home/forge/phpmyadmin/
   git pull -q origin STABLE
   ```
2. Update the path to match your installed PMA path
3. Edit the crontab by `crontab -e` and add this line in there (adjusting the path accordingly again)
   ```
   # Automatically upgrade phpMyAdmin daily (12am)
   0 * * * * /home/forge/pma_update.sh >/dev/null
   ```