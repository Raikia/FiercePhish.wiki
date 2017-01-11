![FiercePhish Wiki](http://i.imgur.com/5WyejWU.png)

You can further secure your FiercePhish install with Google 2-Factor authentication.

## To enable 2-FA:

  1. Login to FiercePhish
  2. Click your username in the top-right and click Profile:

      ![Image](http://i.imgur.com/07xz2IW.png)

  3. Enable Google 2-FA by clicking the button

      ![Image](http://i.imgur.com/QLnbmAn.png)

  4. Import that token code to your mobile device or other Google 2FA application.

      ![Image](http://i.imgur.com/j0YL4jB.png)

### To reset 2FA:

You can reset the 2FA code by clicking on the "Generate New 2FA Code" button.

### To disable 2FA (for yourself or another user):

You can disable 2FA by doing one of the following two actions:

   * Click the "Disable 2FA" button
   * Run: ```php artisan fp:disable2fa``` and answer the prompts

