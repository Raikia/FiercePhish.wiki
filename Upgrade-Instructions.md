![FiercePhish Wiki](http://i.imgur.com/5WyejWU.png)

## Upgrade Instructions

I foresee FiercePhish being installed and deleted from servers many times so that it really doesn't need updating on an individual level (you'd just reinstall it completely).  Large upgrades may have instructions for updating, but in the meantime the following incremental patch update instructions should be sufficient.

**Changelog can be [found here](https://github.com/Raikia/FiercePhish/wiki/Changelog)**
### Incremental patch updates

FiercePhish is under constant development and, as such, as constant updates you can pull down to fix bugs or add new features.  Below are some instructions to do that.  

**Back up your data before doing this if it is vital data**

 1. Be root and move to FiercePhish directory (by default: "/var/www/fiercephish")

    ```
    sudo su
    cd /var/www/fiercephish/
    ```

 2. Put FiercePhish into maintenance mode:

    ```
    php artisan down
    ```

 3. Update FiercePhish git repo:

    ```
    git pull origin master
    ```
 
 4. Update composer/bower packages (and install new ones if they exist)

    ```
    composer install
    bower install --allow-root
    ```

 5. Run database migration (if any)

    ```
    php artisan migrate
    ```
 
 6. Refresh workers

    ```
    php artisan queue:restart
    ```

 7. Take FiercePhish out of maintenance mode

    ```
    php artisan up
    ```

 8. Done!


## Troubleshooting Upgrade

If you are getting errors after upgrading, run (**warning: this will clear all data in FiercePhish**) ```php artisan migrate:reset``` and then ```php artisan migrate```.  Because all the data is cleared, you will have to run ```php artisan fp:createuser``` again to create a new user.

If you are still getting more errors, try completely uninstalling and reinstalling (generally "uninstalling" means killing the VPS running FiercePhish, but you can also just delete "/var/www/fiercephish").  If you are still stuck, open a [GitHub Issue](https://github.com/Raikia/FiercePhish/issues). 

## Data Import/Export

You are able to migrate data from one FiercePhish instance to an updated FiercePhish instance via the [Fast Replacement Feature](https://github.com/Raikia/FiercePhish/wiki/Feature:-Fast-Replacement).  However data imports are only allowed on patch version numbers, not minor version changes or major version changes.  For example: 1.0.0 can be imported to 1.0.5, but 1.0.0 cannot be imported to 1.5.0 or 2.0.0.