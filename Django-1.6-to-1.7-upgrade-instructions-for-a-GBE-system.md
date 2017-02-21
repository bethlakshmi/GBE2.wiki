# Updating from existing data


To use:
1 - sync with latest django 1.7 branch (GBE-806 or master) and reprovision vagrant

** if you are on webfactional - you need to create a new web app in the console, set it to django 1.7 and then upgrade libraries there.  Read web factional docs on how to do this ***

2 - update DB with mysql:

```
mysql -u root -proot
use gbe_dev;
source _(latest copy of GBE production data, or similar)_;
```

3 - migrate in a specific order;

```
./manage.py migrate easy_thumbnails --fake 0002
```
note, at this stage, type 'yes' if this is a circa-Expo 2017 database.  The migration catches that there are unreferenced tables that could be deleted.  Go ahead and cleanup the two equipment related tables in scheduler.  We don't use them.

```
./manage.py migrate cms --fake 0011
./manage.py migrate image_gallery --fake
./manage.py migrate post_office --fake 0002
./manage.py migrate
```
# Create fresh DB

./manage.py migrate

Will create a new empty DB.
You'd need to force a new Admin in there - it doesn't auto create one.