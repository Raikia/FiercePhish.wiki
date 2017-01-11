![FiercePhish Wiki](http://i.imgur.com/5WyejWU.png)

This page details the changes between FiercePhish versions.  You can find the development changelog [here](https://github.com/Raikia/FiercePhish/wiki/Changelog---Development)

# Main Changelog

## v1.1.0 - January 11, 2017
 * Feature: 2FA Google Authentication added ([Issue #26](https://github.com/Raikia/FiercePhish/issues/26))
 * Feature: Added [first_name] and [last_name] variables to email templates. ([Issue #25](https://github.com/Raikia/FiercePhish/issues/25))
 * Feature: Added "APACHE_PORT" to installer which allows you to specify the port for Apache to run on ([Issue #27](https://github.com/Raikia/FiercePhish/issues/27))
 * Feature: UUID is now stored in the database for each email for easy lookups ([Issue #24](https://github.com/Raikia/FiercePhish/issues/24))
 * Feature: New queueing system for importing Target Users, adding Target Users to Lists, and creating Campaigns now allows for better scalability ([Issue #13](https://github.com/Raikia/FiercePhish/issues/13))
 * Feature: General improvements for scalability. FiercePhish has been tested with campaigns up to 40,000 target users ([Issue #13](https://github.com/Raikia/FiercePhish/issues/13))
 * Feature: Added proxy settings for using FiercePhish from behind a proxy or a load balancer ([Issue #14](https://github.com/Raikia/FiercePhish/issues/14))
 * Bug Fix: Added verification of a correct root MySQL password in the automated installer. ([Issue #12](https://github.com/Raikia/FiercePhish/issues/12))

## v1.0.0 - January 4, 2017
 
 * Initial release
