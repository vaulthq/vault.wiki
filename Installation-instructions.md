## System requirements

Vault uses AngularJS and Laravel 5.1 framework, so the server requirements are:

* **PHP** > 5.5.9
* **OpenSSL** PHP Extension
* **Mcrypt** PHP Extension
* **PDO** PHP Extension
* Mbstring PHP Extension
* Tokenizer PHP Extension
* Web server (**nginx**)

## Installing back-end and API

### Prepare code and configuration

1. Clone project into desired location. For this guide we will use `/var/www` as our root directory for storing files. Cloning can be done by running:

    `$ git clone https://github.com/private-vault/vault.git /var/www/vault`


2. Make `api/storage` inner folders writable:

    `$ chmod 777 -R /var/www/vault/api/storage/*`


3. Create database and user for storing secrets. Vault can use any of the databases supported by [Laravel](http://laravel.com/docs/5.1/database), which are:
 
    * MySQL
    * Postgres
    * SQLite
    * SQL Server

    For this example we will use MySQL database `vault`, username `vault-user`, password `vault-password`, which will be running on `localhost`. If you are using other database than MySQL or MariaDB, you will have to edit `app/config/database.php` file and change driver and configuration parameters.


4. Edit environment variables for connection to database. Example file can be found at `api/.env.sample`. You should copy this file to `api/.env`, and make modifications according to your setup, e.g.:
    
        APP_ENV=prod
        APP_DEBUG=false
        APP_KEY=Chahd2um3ahY9eiT5ooG2de8shaeQu7s
        JWT_SECRET=phuu5eefiebawooFofieto5niezae2iu
        
        DB_HOST=localhost
        DB_DATABASE=vault
        DB_USERNAME=vault-user
        DB_PASSWORD=vault-password
        
        CACHE_DRIVER=file
        SESSION_DRIVER=file
        
    **It is critical that you change** your `APP_KEY` and `JWT_SECRET` to random string which is 32 characters long!

### Installing dependancies via Composer

For this step, you have to have Composer installer. Installation instructions can be found here: [https://getcomposer.org/download/](https://getcomposer.org/download/)

5. Install PHP dependancies by running:

    `$ cd /var/www/vault/api; composer install`

### Run database migrations and seeding

6. To create database and seed it, run artisan command:

    `$ php /var/www/vault/api/artisan migrate`
    
    `$ php /var/www/vault/api/artisan db:seed`

7. Generating RSA keys

To generate master RSA key, which will be used for changing user passwords, run artisan command:

     `$ php /var/www/vault/api/artisan key:generate:master`

Remember to write down generated master key. If you want more security, move master private key out of the server to secure place. (key is stored at `storage/keys/master.pri`).

Then, create RSA keys for already exisiting users (type `no` when asked if you want specific user):

    `$ php /var/www/vault/api/artisan key:generate:user`

Copy generated user passwords, which have been printed in the console. You will be able to change them later.

After keys are generated, we have to encrypt already existing secrets using them. Run command:

    `$ php /var/www/vault/api/artisan migrate:old`

## Installing front-end 

### Preparing code

8. Front-end code is available at [vault-front-dist](https://github.com/private-vault/vault-front-dist), which can be cloned using:

    `$ git clone https://github.com/private-vault/vault-front-dist.git /var/www/vault-front-dist`
    
### Configuring web server

9. Backend and Frontend should be served via web server. We will use nginx, as it is lightweight and fast web server. 
    As this is a web based application, use of SSL is highly advised. If you do not have a valid certificate, you can create and use your own - it is better than nothing.
    
    Example server configuration for nginx (`/etc/nginx/sites-enabled/vault`):
 
        server {
           listen          443 ssl;
           server_name     vault.com; # your Vault domain
        
           set $vault_backend "/var/www/vault/api/public"; # path of Vault backend public dir
        
           root /var/www/vault-front-dist/dist; # path of this repository
           index index.html;
        
           ssl on;
           ssl_protocols TLSv1 TLSv1.1 TLSv1.2;
           ssl_certificate /var/www/vault.cert; # path of your SSL certificate
           ssl_certificate_key /var/www/vault.key; # path of your SSL key
        
           location /api {
               root $vault_backend;
               index index.php;
               try_files $uri $uri/ /index.php?$args;
           }
        
           location /internal {
               root $vault_backend; 
               index index.php;
               try_files $uri $uri/ /index.php?$args;
           }
        
           location / {
               index index.html;
               try_files $uri $uri/ /index.html;
           }
        
           location ~ \.php$ {
               include /etc/nginx/fastcgi_params;
               fastcgi_pass 127.0.0.1:9000;
               fastcgi_param SCRIPT_FILENAME $vault_backend/$fastcgi_script_name;
               fastcgi_buffers 8 16k;
               fastcgi_buffer_size 32k;
               fastcgi_read_timeout 60s;
           }
        
           location ~* \.(?:ico|css|js|jpe?g|JPG|png|svg|woff)$ {
               expires 365d;
           }
        }

    This assumes that your php-fpm server is listening on `127.0.0.1:9000`, not default unix socket.

After restarting nginx service you should be able to access Vault via browser, and login with credentials:

    Username: admin
    Password: (printed in step #7)

