[To test out hosted Nextcloud I decided to use a 2gb of Ram Vultr account running Debian 9 Stretch; here is a referral code.](https://www.vultr.com/promo25b?service=promo25b)

Nextcloud was installed to the VPS using the [NextcloudPi Curl Script](https://ownyourbits.com/2017/11/12/nextcloudpi-gets-new-look-and-feel-redis-spdns-support-berryboot-support-debian-installer-and-more/) -- [Click here for the code.](https://github.com/nextcloud/nextcloudpi/blob/master/install.sh)

`# curl -sSL https://raw.githubusercontent.com/nextcloud/nextcloudpi/master/install.sh | bash`

## [A custom subdomain was added by consulting with my domain service.](https://help.nextcloud.com/t/how-to-add-domain-name-to-nextcloud/30023)

1.  You’ll need to setup proper dns with your domain service.  Just login and make a support service chat session; they’ll be able to guide you through the process.

    If desired, you could also use a sub-domain ala *cloud*.companyname.com

2.  Once you've got the domain ready [you’ll need to edit your config.php file to add your new *trusted domain.*](https://help.nextcloud.com/t/adding-a-new-trusted-domain/26)

3.  Be sure to setup a https / SSL certificate to protect yourself.  I use a community project called [Let’s Encrypt](https://letsencrypt.org) directly through the Nextcloudpi-config app.

  Tip: If you use Let’s Encrypt, be sure it is set to auto-renew every three months.

Hope this helps!

Bonus:  once your domain works, you might want to [setup *Pretty URL’s for Nextcloud*. ](https://docs.nextcloud.com/server/12/admin_manual/installation/source_installation.html#pretty-urls-label) This will show files as:

`Companyname.com/s/file`

Rather than 

`Companyname.com/*index.php*/s/file`

It seems that mobile apps might not support Pretty URL's due to the lack of an API.  A bug report for iOS was filed here.