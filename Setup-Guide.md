![FiercePhish](http://i.imgur.com/5WyejWU.png)

This article will give you an overview of the requirements to install FiercePhish, as well as the links to the specific guides.

## System Requirements
* Linux
* PHP >= 7.0
* OpenSSL PHP Extension
* PDO PHP Extension
* Mbstring PHP Extension
* Tokenizer PHP Extension
* Rewrite PHP Extension

## Installation Guides

### Automated Installation - [Link to Guide](https://github.com/Raikia/FiercePhish/wiki/Automated-Installation-Guide)

This is the recommended installation method. However, the installer only supports a couple Linux distributions.

**Supported OSes**
* Ubuntu 16.04
* Ubuntu 16.10
* Ubuntu 18.04

The automated installer can also install and configure Postfix (SMTP) and Dovecot (IMAP).

_If you would like an additional operating system distribution supported, please [submit a Github Issue](https://github.com/Raikia/FiercePhish/issues)_

Ubuntu 14.04 installation guide can be [found here](https://github.com/Raikia/FiercePhish/wiki/Ubuntu-14.04-Installation-Guide)

### Manual Installation - [Link to Guide](https://github.com/Raikia/FiercePhish/wiki/Manual-Installation-Guide-(FiercePhish))

This is much more of a manual process to install FiercePhish, but it can be useful for dealing with a non-Ubuntu system (or if you are going to help develop FiercePhish).


### Supervisor Installation - [Link to Guide](https://github.com/Raikia/FiercePhish/wiki/Manual-Installation-Guide-(Supervisor))

This is a guide to install and configure Supervisor for FiercePhish's background workers.  It is extremely easy to configure and is basically required to make sure the background worker doesn't die.


### Postfix/Dovecot Installation - [Link to Guide](https://github.com/Raikia/FiercePhish/wiki/Manual-Installation-Guide-(SMTP-and-IMAP))

This is a guide to install and configure Postfix and Dovecot for FiercePhish usage. This is _not_ required, as you can [use Mailgun to send emails as well.](https://github.com/Raikia/FiercePhish/wiki/Email-Configuration-Options)

### Alternate Email Options - [Link to Guide](https://github.com/Raikia/FiercePhish/wiki/Email-Configuration-Options)

FiercePhish can use other systems aside from Postfix to send email.
