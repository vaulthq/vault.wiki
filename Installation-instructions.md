## System requirements

Vault uses AngularJS and Laravel 5.1 framework, so the server requirements are:

* **PHP** > 5.5.9
* **OpenSSL** PHP Extension
* **PDO** PHP Extension
* Mbstring PHP Extension
* Tokenizer PHP Extension
* Web server (**nginx**)

## Installing back-end and API

### Prepare code and configuration

1. Clone project into desired location. For this guide we will use `/var/www` as our root directory for storing files. Cloning can be done by running:

    `$ git clone git@github.com:private-vault/vault.git /var/www/vault`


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

### Run database migrations and seeding

5. To create database and seed it, run artisan command:

    `$ php /var/www/vault/api/artisan migrate`
    
    `$ php /var/www/vault/api/artisan db:seed`

6. @todo
    Clone front
    Create nginx config
    install https
    test everything
