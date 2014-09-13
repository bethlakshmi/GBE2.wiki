# Types of Calendar

There are way too many parts of events to show on one page.  It would be too big to fill the page.

There are 3 types of Calendar that we wish to display.  This can be subdivided entirely by event type.

* **The Conference** - all items that are convered by a conference pass (or a Whole Shebang).  This is all Classes, Panels and Workshops and nothing else, and these 3 event types are not seen in other calendars.  The Conference takes place is a dedicated set of specific rooms.  Conference rooms are not double booked at the same time.

* **Shows & Special events** - everything that must be paid for that isn't in the Conference and also Drop in Classes.  That includes Drop in Classes (free), Shows (ticketed or Whole Shebang), Special Events (there are a bunch of one offs where it is not worth it to have an event type - Pool party, tea party, art show, fashion show, lunch w. legends, etc - all are Whole Shebang, some are Socialite, some are the cheap GBE pass), Master Classes (class fee only).  These happen all over the place, the number of rooms is highly variable.  Events can be double booked into a room (Art show, vendors, and fashion show are all in one place).

* **Volunteering** - all volunteer items - no ticket needed.  Can have multiple events in a single space.

**Navigation**

1 - Menu items include links to the calendar type.  Viewer selects the calendar type.

2 - A given calendar type will appear for multiple days.  Sat/Sun at least, also Thurs, Fri or Monday.  Viewer can scroll up and down (top = start, bottom = end of calendar) to go forward and back through time.  -- or -- there is a clickable way to view each day and navigate between days.

3 - For a given time, all items of the appropriate types are visible, organized by rooms.  All items in a given room at a given time are shown.  Preferably as columns of the display.

4 - start time and end time is obvious by the size of the row.  Row size is at least by 1/2 hour block.  Can't think of a reason for more granularity than that.

5 - Each item shows title of event, type of event and (if space allows) - person running the event (for some types - class/workshop = teacher, panel = moderator, master class = teacher - but not others)

6 - The item is clickable, clicking the item gets the user to [Display Calendar Items](https://github.com/bethlakshmi/GBE2/wiki/Display-Calendar-items) use case.

# Nice to Have Later

Calender on/off display per calendar.

When we are first sorting out any of these 3 calendars, it would be a nice to have switch (can be controlled in Admin) for on/off so that the messy scheduling process is obscured until the schedule is somewhat hardened.

On/off would both control the public display of calendars and calendar menu items:
- On = displayed in publically available menus and to any user (no login required)
- Off = displayed in special menu item, and only for people with scheduling privilege