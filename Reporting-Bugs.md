![FiercePhish Wiki](http://i.imgur.com/5WyejWU.png)

Occasionally something breaks that I can't foresee.  That's why you're here!  Follow the instructions below to gather as much information as you can for a bug report.

## Log files to include

FiercePhish v1.2.0 and later provides you with a log export feature under "Settings" --> "Logs".  Click "Download Logs" and attach them to your GitHub Issue.

Otherwise, these are the most important logs:

* Laravel.log, by default stored in ```/var/www/fiercephish/storage/logs/laravel.log```
* Apache log, by default stored in ```/var/log/apache2/error.log```
* Postfix log, by default stored in ```/var/log/mail.log```

## Installation log

If you are having problems with the automated installer, you can either set "VERBOSE=true" for [method #1](https://github.com/Raikia/FiercePhish/wiki/Automated-Installation-Guide#installation-method-1-remote-curl-download) or run ```./installer.sh -v``` for [method #2](https://github.com/Raikia/FiercePhish/wiki/Automated-Installation-Guide#installation-method-2-local-installation-run).

Once you have verbose enabled, redirect the output to a file (and give me the log file):

 * For [method #1](https://github.com/Raikia/FiercePhish/wiki/Automated-Installation-Guide#installation-method-1-remote-curl-download):

     ```curl https://github.com/Raikia/FiercePhish/blob/master/installer.sh | bash | tee log_file.txt ```

 * For [method #2](https://github.com/Raikia/FiercePhish/wiki/Automated-Installation-Guide#installation-method-2-local-installation-run):

     ```./installer.sh -v | tee log_file.txt```


## Screenshots and debug mode

Screenshots of the bug are hugely helpful, as are reproduction steps.  You can even set "DEBUG" mode on, both via the web interface ("Settings" --> "Configurations" --> "Application Debugging"), or via the configuration file (by default located in "/var/www/fiercephish/.env") (set "DEBUG=true", then run "php artisan config:cache").


## Give as much information as possible!

Bug reports are only as useful as the amount of information provided.  The more you provide, the faster I can fix the bug to get a fix out to you!

## Report the bug

Once you have all the information above, go to [Github Issues](https://github.com/Raikia/FiercePhish/issues), click "New Issue", and put all the information together in there.