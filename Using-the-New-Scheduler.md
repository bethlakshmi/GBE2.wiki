
Notes for the new scheduler, currently on http://gbeadmin.webfactional.com/scheduler/manage/  

Just below the menu bar, you’ll see a series of tabs for the different conferences.  The default is the current one (“**GBE2018**”); the data from the current conference hasn’t been imported back to the test server, so there’s not a lot to play with. 

Below the tabs you’ll see a series of filters you can use to limit the schedule information you want to see.  

You can select the **Day** (the Thursday - Monday of any given conference).  These are checkboxes so you can select more than one.  For now, just click Sat, Jan 6
The **Calendar type**: _General_ will show you events like Drop-in classes, Master classes, events in the Exhibit Hall, parties, and shows; _Conference_ shows you classes that are part of the Conference; and _Volunteer_ shows you all volunteer shifts.  These are checkboxes so you can select more than one.  For now, just click _Volunteer_.
**Volunteer Type** allows you to select … well, the volunteer types by interest.  We’re going to be tweaking these to breakdown some of the technical ones, and possibly combine some other ones.  Note: only events on the Volunteer calendar have an associated volunteer type, so if you select General or Conference and one of the Volunteer Types, you’ll get zero results.   These are checkboxes so you can select more than one.  For now, just click _Stage Manager_. 

With _Sat, Jan 6 + Volunteer + Stage Manager_ selected, click the **Filter** button.

The page now displays the two stage management shifts that were created for Saturday, Jan. 6, 2016 in a table.  Above the table is the **Toggle Column(s)** option.  Clicking on the name of any given column will hide it or make it visible if it is currently hidden.  Each of the three Calendar Types display a different but overlapping set of columns.  
Next to the list of Column names is the **Search** field.  It only searches the information displayed on the table, so you cannot use it to search for a specific volunteer (from here).  

The eight columns displayed on the Volunteer calendar are:

**Title** - whatever the shift has been named.  In the case of roles associated with a show, we use the convention “Show name - role” (I.e., Main Event - Soundboard Op) so that all of the volunteers for a given show are grouped together.
**Location** - where the event (in this case, volunteer shift) is happening.
**Date/Time** - when this particular event is happening.  N.B.: there’s a known bug that when you sort by “Date/Time” the data is parsed in alphanumeric order, so you can get some pretty weird results.
**Duration** - the length of the event in hours (so 90 minute is 1.5)
**Type** - what sort of event is this? For Conference and Volunteer, they’ll read “class” and “volunteer” respectively, but the General events 
**Current Volunteer** - that is the numeric count of volunteers currently assigned to that particular event (volunteer shift)
**Max Volunteer** - the maximum number of volunteer wanted for this shift.

You can click on any of the above seven columns to sort by them.  Shift-click on multiple columns to sort by two columns in conjunction.  There’s a known bug that when you sort by “Date/Time” the data is parsed in alphanumeric order, so you can get some pretty weird results when using this column.  Best to avoid it.

**Actions** is the last column.  You cannot hide it and sorting by it doesn’t do anything since all the fields are the same.  The five icons are **View** (the eye), **Copy** (the two sheets of paper), **Delete** (the trash), **Edit** (pencil) and **Add** (plus sign).  The last two (**Edit** and **Add**) won’t display on historical conferences.

Clicking **Edit** (the pencil) will allow you to staff a particular shift.  Click the _Edit_ icon on the first row (Stage Management, Jan 6, 8:00 AM).  You are taken to a screen which displays the basic information about the event (Title, Description, Location, Day, Time, etc.) in editable fields.  All events also display the fields Teacher, Moderator, Panelists, and Staff Lead but please don’t use them unless you’re editing information on a class.

Below the basic data is the **Volunteer Allocation** pane.  You can assign any user on the system as a volunteer, but it’s best to use people who are interested and available.  Below Volunteer Allocation is a list of **Volunteers for The Great Burlesque Exposition 12**.  This are the folks who have signed to volunteer.  By default, they are sorted by _Level of Interest_ and _Availability_, so the most interested people who also have indicated that they are available at that time are listed first.  To assign someone to the shift you are viewing, select the role you want them in (in most cases, “Volunteer”) and click Assign.  

If you over-assign a shift (I.e., you add a third volunteer to an event that has a maximum volunteer of 2), you’ll get a warning message, but you’ll be able to do it.  Likewise, if you add someone who has already been assigned to something else in that timeslot (I.e., has a schedule conflict), you’ll get a warning, but you’ll be able to do it.  Once a volunteer has been assigned to a shift, they receive an email saying so.

Feel free to mess about on the Test server; it doesn’t actually send email to the end users.