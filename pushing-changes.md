## Pushing updates to the live site

Some notes, need much revision. 

* There is a clone of the repo on the server at /git-drop/GBE2. Pull to this clone to get latest versions onto the server. (no need to sftp)
* there is a directory called /old-site which can be used to hold the initial state of the site before you start messing around with it. I strongly suggest that you make use of this:
    cd /django
    cp -r . /old-site
* Live code is in the live code directory, aliased as /django. cd into the live directory and copy appropriate files
** Note: if you want to copy in bulk with cp -r you must ensure that you preserve the server copy of settings.py and also ensure that django-key.txt exists and is correct.
* there are complications regarding the public directory which I don't have time to write up fully at the moment. This directory serves styling for the main site and for the admin, and is also the location for upload directories. For now, treat it as fragile, and let me (Jon) know if you break styling or upload. 
* remember to start the django virtual environment before trying to use manage.py or it won't work. There is an alias for this, just type
    djangoenv
* if changes to the code require database changes, first try syncdb. If that works, great. If not, use dbshell to tinker with the sql by hand. Betty and Jon are resources for this. 
* if you are playing with the server and get into trouble, call Jon. 