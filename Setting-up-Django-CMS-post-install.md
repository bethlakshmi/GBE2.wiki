## Assumptions
This instruction assumes you've got:
- the code from this repository installed
- the requirements.txt run and any odd problems addressed
- a collect static done
- a db sync done (syncdb --all)
- a migrate done (migrate --fake)
- any local settings configuration done
- any desired GBE related test data installed
- absolutely no CMS related data 

And now the code is running.

## Changes that are out of scope

The CSS style sheets loaded as separate files and the styles of any already defined HTML element are not changeable via GUI manipulation at this time.  Elements that are configurable can overload their styles to override the existing style assumptions.

The following style elements are included in the baseline code:
- the background image
- the basic layout of page spacing - the banner, menu, body, footer
- the CSS of the menu - which is fairly involved 
- the styles available in the CMS attribute "Styles"
 

## First Page hit

When first loading GBE you will get - when hitting "http://yourserver/"

- if in DEBUG - a Django CMS welcome page that implies nothing in GBE exists.  If you great the first page, you'll get the familiar GBE look and feel

- if DEBUG = False - an error:
[[images/landing_page_error.png|width=400px]]

This is here because there is no landing page - once a landing page is created, the problem will stop.

## Create Home Page & initial setup

* Login as the super user or any user with edit permissions on django-cms 
* Go to <site>/?edit
* Select www.example.com --> Administration
* In the sidebar, go to "Sites"
* change www.example.com to the Burlesque Expo domain and give it the name.
* www.example.com changes to The Great Burlesque Expo 

* Go to Pages in the sidebar
* Add a Page - name it whatever you like, give it a slug, Save it 
* Go to that page - you may need to hit refresh

### Make a Header

### Make a Footer


