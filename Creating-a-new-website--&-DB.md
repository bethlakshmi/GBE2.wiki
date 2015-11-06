# New Install

Betty uses the interface at:

    my.webfaction.com

To do this.  Betty has passed around the list of passwords including the login to this.  There is one web login, so if you've ever sent them a ticket for support - that's the same login.

Process for setting up a new subdomain & site:

1. Login in with the right username.  The username controls which site you are working on (live account/server vs. test) so be clear which one you are using.

2.  set up subdomain in Domains/Websites —> Domains
 - select "Add new domain"
 - the defaults are fine, the site will work w/out an email

3.  go to Domains/Websites —> Websites - create a new website, reference the subdomain from step 1 - (there is an auto complete text field which will try to give you valid recommendations)

  - set up a django 1.6.5 server with python 2.7 for the “/“ path - let’s call this “gbesampleapp” for later reference
   ** to see what would happen, I've used django 1.6.11 on both live and test and it appears to function well.
 
  - set up a static server for the “/static” path as recommended - and name something you can remember (gbesampleappstatic is my convention)

  - set up a second static server for the “/media” path - this allows django to run in debug=false mode - and name something you can remember (gbesampleappmedia is my convention)

  - refer to the django setup support documentation when in doubt:  

      <https://docs.webfaction.com/software/django/getting-started.html?highlight=django%2520setup#getting-started-with-django>

4. Use Databases -> Databases to create a new database, or choose an existing DB to reuse.  Pick a username or create a clean one.  I tended to use a test DB password for ease of use and aim to have a separate account/password for the live site.

5. To test email, an email account is needed in web factional.  This doesn't have to be the target for responses.  GBE 2015 lived quite fine last year with no one checking the mail, because the "from" address on all email was the webdev account that goes to Betty and/or Scratch.  But an account to access the mail server is needed.

6. Go to mail chimp if desired and set up a list and an API key
 - the api key is in the accounts area
    * API Key - in the upper right of the landing page, select account.  
    * Then Extras -> API Key.  
    * Then use the "Create a Key" button.  
    * I recommend one per configuration, these are keys, after all, and we can create more than one, so let's save the pain and suffering of rekeying everything.  
    *Right now, Scratch's account has 1 for test and 1 for live.

 - the list can be made in the lists area - to get parameters below, make an enrollment form of the type "super slick" and harvest the data from there - the URL, User, and APP ID will all be there.  They are part of the form 
post:
      * In the upper left there's 3 horizontal lines - click and select Lists
      * Make a new list, or if you are using the burlesque expo mail chimp, you could reuse site test as a list, I planned that to be a no-use list that we use for testing, but if you use it, realize that multiple installs could be using it.
      * Choose your list, Choose Signup Forms, Choose Embedded Forms, Choose Super Slim
      * Look at the embedded code - everything you need is in this line:

    ` <form action="//**[MC_API_URL]**/subscribe/post?u=**[MC_API_USER]**&amp;id=**[MC_API_ID]**" method="post" id="mc-embedded-subscribe-form" name="mc-embedded-subscribe-form" class="validate" target="_blank" novalidate>`

  Get the bolded values and reuse in step 8.

7.  Log into an ssh session and get the github code from the needed branch, and upload the code to the sample app:
    ```
    cd ~/git-drop
    rm -rf GBE2.old
    mv GBE2 GBE2.old
    git clone https://github.com/bethlakshmi/GBE2.git
    cp -r ~/git-drop/GBE2/expo/ ~/webapps/gbesampleapp/
    ```

8. create a file in ~/webapps/gbesampleapp/expo/expo for local_settings.py - 

    ```
    SECRET_KEY=
    #Insert a secret key - new ones can be made from the Net.

    DEBUG = False 
    TEMPLATE_DEBUG = False

   ALLOWED_HOSTS = ['domain created in step 2']
   LOGIN_REDIRECT_URL = '/'

   DATABASES = {
       'default': {
            'ENGINE': 'django.db.backends.mysql',
            'USER': 'user created in step 4',
            'PASSWORD': 'password  created in step 4',
            'HOST': '',
            'PORT': '',
        }
    }

    # From Step 3
    STATIC_ROOT = '/home/gbelive/webapps/gbesampleappstatic/'
    #STATIC_ROOT = '/'
    MEDIA_ROOT = '/home/gbelive/webapps/gbesampleappmedia/'

    # See Step 6 for how to set up the MC stuff
    MC_API_KEY = '[from step 6]'
    MC_API_URL = '//[from step 6]'
    MC_API_USER = '[from step 6]'
    MC_API_ID = '[from step 6]'

    # From step 5
    EMAIL_HOST = 'smtp.webfaction.com'
    EMAIL_HOST_USER ='[set up in step 5]'
    EMAIL_HOST_PASSWORD = '[set up in step 5]'
    DEFAULT_FROM_EMAIL = '[pick an email is checked, don't just send it to betty, please.]'
    SERVER_EMAIL = '[have been using the same as DEFAULT_FROM_EMAIL]'
    EMAIL_USE_TLS = False
    USER_CONTACT_RECIPIENT_ADDRESSES = ['[contact email address - I have yet to see this be used]']
    ```

9. do “mkdir static” in ~/webapps/gbesampleapp/expo/expo  - nothing will ever get copied here, but I needed it to make settings work.

10. update ~/webapps/gbesampleapp/apache2/conf/httpd.conf and remove “myproject” and replace with “expo” in multiple locations - WebFactional gives details in the link above.

11. - remove ~/webapps/gbesampleapp/myproject as it’s superfluous - it may trigger errors if you haven't configured correctly.  I find it easier to fix the "can't find myproject" type errors than to figure out why it's running myproject when it should be running expo.

12.  got to ~/webapps/gbesampleapp/expo and...
    ```
    python manage.py collectstatic
    python manage.py syncdb
    python manage.py  migrate
    ```

13. - restart the server (in ~/webapps/gbesampleapp/apache2/bin/restart)

14. - try with a web browser, refresh a few times, if this doesn’t work, check error logs and be ready to wait an hour or two if there is no logging information - DNS tables take time to populate.

     If it still doesn’t work, the next step is verifying the settings and then check the ~/logs/user/error_gbesampleapp.log - if there is no such log, it’s almost a given that the app isn’t up and running or the site hasn’t been mapped to it.  

    Failing that, check the other logs.

    Failing that, ask for help.

15.  - When it's up, check the /admin and update the Sites area with the correct hostname and the site name.  This impacts the django-cms header (the site name... in a basic install, the default is example.com), and also the communication that comes from the email for password reset.  If you don't have a hostname that is valid for the site, password reset email links will not work.

16.  - Install and configure the cron jobs that take care of routine tasks outside of Python/Django and the webapp itself.  There are four of them that matter, and they can be found in the cron directory of the repository.
  
- trans_cron.sh
        This shell script fires off the transaction processor, transaction_cron_job.py.  It sets some shell variables so the Python script has a functional environment to work in, which itself just configures the Django environment, imports the appropriate model from the webapp, which, in turn pulls in completed ticketing transactions from Brown Paper Tickets.  It should run every minute.

- remote_backup.rc
        This shell script backs up important files to a remote location via ssh secured rsync.  It used a remote public key, so anyone should be able to look at the script and figure out how to access the backups.  Currently, the backups reside in a remote user account on a server at paxdraconis.org.  Since paxdraconis also has offline storage, it is considered sufficient for the moment, but a conversation about better offsite storage for our backups would be wise.  Currently included in the backups are all of our image files, a current copy of the local_settings.py file (need to update this to include a timestamped repository of settings files as they change, so things like the appropriate passwords for db backups do not get lost in the shuffle between sites), and a mysqldump of the database from db_backups.rc.  This should run either daily, or twice daily.

- image_resize.py
        The Python script checks for new images that have been uploaded, and creates thumbnails of them, storing them in a place where Django can automatically use them in place of the originals.  This allows for much better load times on any page that has more then a couple of images.  It should run every five minutes.

- db_backup.rc
        This shell script creates a backup of the database used by the GBE webapp, as a mysqldump.  It then checks that the backup is different from previous versions, and deletes it if not.  It keeps two local database backups, and attempts to scp new ones to paxdraconis.  Failing this, remote_backup.rc will catch new backups and rsync them to paxdraconis.  Movig our database backups to a Django export type backup, as opposed to a mysqldump backup, would be an obvious improvement.  This script should be executed daily, or up to four times a day during peek usage (such of Jan and Feb).


# Updating

Only do steps 7, 12, 13, 14, 15 and then verify the new additions and do a regressive test.

