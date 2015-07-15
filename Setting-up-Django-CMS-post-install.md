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

### Editing a Page
* Go into Edit mode (on the top bar, switch from "Live" to Draft)
* Edit the Structure (Structure|Content is in the top bar in edit mode)
* You'll see three sections - these are controlled by the base Django template that the developers can edit. 

[[images/Basic Editing.png|width=600px]]
 
* The sections are:
  * Banner - grey in color - appears on every page, unless we create a special template in our gbe pages that omit it.
  * Big_Block - where flexible content can go.  Notice that it's BLACK - showing that the content changes for each page.
  * Footer - grey in color - appears on every page, unless we create a special template in our gbe pages that omit it. 

* There are two basic templates that Betty set up - Big Block of Text and Three Columns - we can make more if other layouts are useful - it's pretty easy.  Templates control everything HTML-related that CAN'T be edited in Django-CMS

### Make a Header
The placement, width and spacing around the banner are fixed, they are stored in a CSS file that isn't editable... yet.  But anything can go in there.

* Go to the Banner section on ANY page 
* Use the icon on the far right to add content
* To add a picture - select Filer --> Image
* The Image Window that pops up controls settings for **this** image being rendered in **this** place.  In this case, that's on every page... but for content that is unique to the page, it would only happen on a single page.

[[images/Image Window.png|width=600px]]

* Enter choices here, of note:
    * Caption Text - is the hover box on top of the image
    * Alt Text - shows up if the image is broken or the browser can't render it
    * The More ... section - has some cool stuff on linking the picture to things
    * The sizing stuff works, but I've had troubles with some forms of alignment - test this section carefully and talk to Betty if it doesn't work.
* Choose an image with the magnifying glass... this will take you to the Filer... (see below) - create folders as you like and add the picture for the page banner.  Select it, and it will be populated on the Image add window.
* Save the Image window and the new Banner appears.

### Make a Footer

* Go to the footer section in the structure view
* For text - use the content selection icon to choose Generic --> Text
* Paste in Footer Text.
* NOTE the footer text is white on white so it won't show up on a white background.  Save it and check the text on the content view.

Having made the footer and the banner is a good time to save the draft and possibly publish.

### Using Filer

The filer tool is a cross-site file organizing tool.  It creates a storage system in the file system of the site that transcends any given page, so images and other stuff stored through filer can be accessible in any page, and with different settings layered on it.

As described in "Make a Header" - Filer can be accessed through page content by adding what you want to a page.

It can ALSO be accessed through the Admin:
* go to Adminisitration... in the top banner
* go to Filer->Folders and you'll see the same stuff shown here:

[[images/Filer Basic Window.png|width=600px]]

* I set up folders that made sense to me - Page Assets for general branding stuff, and the year folders for the rolls of winners, Howard Award Winners for the slideshow.
* Items can be copied, moved between folders and other operations with the pulldown at the top of any folder and the use of checkmarks.  The red X is the delete.  Click on the item to get the details you can edit.
* There is also the idea of "Thumbnails" in the sidebar.  Theoretically one can set a thumbnail type (say 200X200 px) and then use it when adding an Image to set a standard setting of how to thumbnail it in a given place.  I haven't played with this enough to feel confident.


### The Text Editor & Styles

Accessible when you select "Text" within any content holding block.

[[images/TextEditor.png|width=600px]](images/TextEditor.png)

* Can edit text within the space of the Div it's stuck in.
* "source" will edit things, but some things don't work if they conflict with existing CSS or aren't translated properly by the editor.  At times I've had to use inspect element in Firefox to figure out what the problem was.
* there are 3 styles (can be seen in the content type General->Styles) that can be used with the source of the text editor as classes:
   * 20th Century Poster - the funky art deco text in large size
   * Large, Plain font - the large plain font subtext used as subheaders in the original site
   * Regular Text - the small text used as normal text throughout the original site.
* divs, sections, and paragraphs can be layered in this and styled - for an example, see the BIG_BLOCK content in the Home page.
* the reverse "L" looking button next to "CMS Plugins" is great for seeing layout within the block of text
* some (not all) other Django-CMS stuff can be put in here - images do work now that I added styling for alignment.  I recommend using the Filer Image sizing stuff instead of trying to do it yourself.

## Make the Home page

* Create 2 columns with the Multi-grid tool - make one 66% and one 33%
* Put a text item in each column
* Paste the blocks of text from the left and right columns into their appropriate places - most of the styling will stay, I had to add a padding of 10px to the text to better align the spacing.
* Create Slideshow:
    * Go to Generic -> Slider
    * Create a Folder for the pictures in the slideshow - all pictures must be in the same folder
    * Upload the pictures - all pictures can be done at the same time, but you can come back and add to the folder (through Filer in administration) later.
    * Pick the folder (note the arrow button next to the folder name)
    * Enter title, size, rules about how it will cycle, etc.
    * To see changes, you should publish the draft - it won't cycle normally in the edit mode.
* Add GoFundMe - in the left-most column (33%) it's GBE Plugins -> Go Fund Me Widget
* Add Email signup - same deal - GBE Plugins -> Subscribe to Email
    * Also - add a text item with any instructions - I added both a style item and text to show a way of forcing text styles w/out editing source code.


## About us pages:

Page: Information - used to be the "About Us" header in the menu - using a header to navigate to a page is no longer available.

* 1 big text box

Page: Get In Touch

* 2 columns in multigrid, 50% each
   * 1st column is the "Drop a Line" plug in
   * 2nd column is the "Subscribe Email" plug in
   * For fun, I added - Follow us on facebook - a plugin I made, because it was easy.  It lets people subscribe/unsubscribe to our business.  It's freaky in that if you are following already, it shows a checkmark and let's you toggle on and off.

## Roll of Winners:

Easily our most intense page.

[[images/RollofWinnersStructure.png|width=600px]]

The page is a series of:
- multi-column plug ins - 1 multi-column plugin is 1 row.
- 2 columns per plug in - alternating - the first row is 33%/66%, the next row is 66%/33% - I did fool around with some padding in CSS to make sure there was useful whitespace.  That won't be editable easily, but the style element is a good wrapper through which a div with padding and margins can be inserted to achieve a similar effect.  If there is too MUCH padding/margins, let Betty know and we can tweak the white space.

[[images/Multicolumns.png|width=600px]]

- narrow column is a header (style = 20th century poster font), and text box
- fat column is the tuned betty fork of image gallery
- at the bottom of the page, things get freakier - a video is embedded on the second to last "row" (ie multi-column unit), and a snippet is used to insert the facebook content injection.  Snippets are pretty dangerous - they provide the vehicle for a XSS attack because the user can literally post ANYTHING.  Before we open this up to more than Scratch + devs, we should seriously think about whether this is worth it.

## Galleries - especially the Betty Fork

The Image Gallery we're using is a customized version of a public image gallery.  They claimed to offer "styles" (ie, class tags added to the html it generates) but then the template for the plugin didn't follow through.  Betty did quite a lot of tuning to make the styles appear as desired, and also to provide things like hover text.  Because of that, more tuning in this is pretty easy, because the fork is already set up.

Galleries are:

* In the content/structure area and can be added to any page.
* In the Admin sidebar and can be edited independantly of any given insertion into a page.

When inserting into a page, the first popup lets the user pick:

[[images/Gallery1.png|width=600px]]

1 - The gallery they want
2 - The type used to display it.  Adding a display type is pretty easy.  Customizing it to display nicely with CSS is the hard part.  I've updated the HTML creation so that nearly every element includes a class="<chosen type>" attribute.  This lets us add customizations that we like pretty easily - but there is still a CSS upload.

When no gallery is available, or a new gallery is desired, the "+" is a good option.  It'll popup the next screen:

[[images/Gallery2.png|width=600px]]

Much of the info on this page - title, dates, location - are all displayed, but may not be desirable.

Every gallery is linked 1 to 1 with a folder.  I haven't tried putting together nexted folkds  
