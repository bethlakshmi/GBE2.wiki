## Pushing updates to the live site

Some notes, need much revision. 

* There is a clone of the repo on the server at /git-drop/GBE2. Pull to this clone to get latest versions onto the server. (no need to sftp)

`git clone https://github.com/bethlakshmi/GBE2.git`

* there is a directory called /old-site which can be used to hold the initial state of the site before you start messing around with it. I strongly suggest that you make use of this:

     `cd /django`

     `cp -r . ../old-site`

* Live code is in the live code directory, aliased as /django. cd into the live directory and copy appropriate files
** Note: if you want to copy in bulk with cp -r you must ensure that you preserve the server copy of settings.py and also ensure that django-key.txt exists and is correct.
* remember to start the django virtual environment before trying to use manage.py or it won't work. There is an alias for this, just type
    djangoenv
* now that you have got all of the files from the repo and into position, and you have the virtual environment running, it is necessary to run manage.py's collectstatic target to gather static files into the public directory. Run this command (from /django, not from /django/expo):

    python manage.py collectstatic

and then realize that you've just overwritten any images and files that have been uploaded. Fortunately, you did copy them to old-site, right? Retrieve them now. 
* if changes to the code require database changes, first try syncdb. If that works, great. If not, use dbshell to tinker with the sql by hand. Betty and Jon are resources for this. 
> NOTE from BETTY:  When I ran a db cleanup, I found that python manage.py sqlclear gbe didn't clean everything up, I had to go into the a2hosting.com site, use cpanel and drop all the tables through several iterations to get all the indexing of foriegn keys to let go.  This could be because I put the database into an indeterminate state with some other loading issues.  After clearing out all tables, I was able to python manage.py dbsync and it went through the install process (asking for an admin account) as expected.

* After a DB total update, make sure that in the Admin the "Sites" value is burlesque-expo.com not example.com - or email for password resets will look funny.

* User creation - there is now a sql file in ~/etc/gbe_important_files/make_users.sql - that runs an insertion script for our named user collection.  All users have very, very predictable static passwords - so if any user changes a password, this will reset it.  I ran this in the cpanel phpmyadmin GUI, but I suspect it can also run command line in the python mysql prompt - it's very benign sql.

* if you are playing with the server and get into trouble, call Jon. 