# Updating from existing data

To use:
1 - sync with latest django 1.7 branch and reprovision vagrant

2 - update DB with mysql:

```
mysql -u root -proot
use gbe_dev;
source _(latest copy of GBE production data, or similar)_;
```

3 - migrate in a specific order;

```
./manage.py migrate easy_thumbnails --fake 0002
./manage.py migrate cms --fake 0011
./manage.py migrate image_gallery --fake
./manage.py migrate post_office --fake 0002
./manage.py migrate
```
# Create fresh DB

- the problem right now is that image_gallery causes failure when it's in the settings file.  Still researching.