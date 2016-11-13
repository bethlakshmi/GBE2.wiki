## Pushing updates to the live site

Some notes, need much revision. 

* There is a clone of the repo on the server at /git-drop/GBE2. Pull to this clone to get latest versions onto the server. (no need to sftp)

`git clone https://github.com/bethlakshmi/GBE2.git`

* there is a directory called /old-site which can be used to hold the initial state of the site before you start messing around with it. I strongly suggest that you make use of this:

     `cp -r webapps/gbetest/expo old-site`

* Live code is webapps/gbetest/expo, aliased as django (type "django" anywhere to return to here). cd into the live directory and copy appropriate files

For a whole copy from git-drop:

     'cp -r git-drop/GBE2/expo/ webapps/gbetest/'
     'cp old-site/settings.new webapps/gbetest/expo/expo/settings.py'


** Note: if you want to copy in bulk with cp -r you must ensure that you preserve the server copy of settings.py 
 settings.new is the settings as of 11/22/2014
* now that you have got all of the files from the repo and into position, and you have the virtual environment running, it is necessary to run manage.py's collectstatic target to gather static files into the public directory. Run this command set:

    django
    python manage.py collectstatic

and then realize that you've just overwritten any images and files that have been uploaded. Fortunately, you did copy them to old-site, right? Retrieve them now. 
* if changes to the code require database changes, first try syncdb. If that works, great. If not, use dbshell to tinker with the sql by hand. Betty and Jon are resources for this. 
> NOTE from BETTY:  When I ran a db cleanup, I found that python manage.py sqlclear gbe didn't clean **anything** up, I had to go into the https://my.webfaction.com/websites site, go to Databases tab, databases subtab, log into mysql (link on the table) with gbegbetestdb and same old password and drop all the tables through several iterations (4 repetitions cleared them all.  Do NOT leave auth_users - it will not work) to get all the indexing of foriegn keys to let go.  After clearing out all tables, I was able to python manage.py dbsync and it went through the install process (asking for an admin account) as expected.

* After a DB total update, make sure that in the Admin the "Sites" value is burlesque-expo.com not example.com - or email for password resets will look funny.

* Ticketing - if you have utterly hosed the database, you have destroyed tickeing information.  The critical information to save before and DB redo is in Ticketing -> Brown paper settings

* if you are playing with the server and get into trouble, call Jon. 


**Total command sequence for Test:**

    cd ~/git-drop
    rm -rf GBE2.old
    mv GBE2 GBE2.old
    git clone https://github.com/bethlakshmi/GBE2.git 
    cp -r ~/git-drop/GBE2/expo/ ~/webapps/gbe2016test/
    cd ~/webapps/gbe2016test/expo
    python manage.py collectstatic
    python manage.py migrate

**Total sequence for live**

    cd ~/git-drop
    rm -rf GBE2.old
    mv GBE2 GBE2.old
    git clone https://github.com/bethlakshmi/GBE2.git 
    cd ~/webapps/gbelive/expo
    cp -r ~/git-drop/GBE2/expo/ ~/webapps/gbelive/
    python manage.py collectstatic
    python manage.py migrate
