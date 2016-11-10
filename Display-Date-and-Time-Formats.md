There are several Date and Time formats available within the settings.py file, each with a slightly different function.  In summary, they are:

*  TIME_FORMAT  - to display times on their own, ex: 2:00 p.m.
*  DATE_FORMAT  - to display dates on their own, Fri, 7th July, 1492
*  DATETIME_FORAMT  - to display date and time together, usually DATE_FORMAT + TIME_FORMAT
*  SHORT_DATETIME_FORMAT  - short version of DATETIME_FORMAT, for use in tables, grids, etc
*  DURATION_ FORMAT  - hours and minutes with AM or PM, how long things last
*  DAY_FORMAT  -  Name of the day of the week, ie: Sunday, can be set to Sun, etc

They are primarily used in either views or templates.  To use them in the views, first you need to import the format filter from utils and the formats from settings.py:

    from django.utils.formats import date_format
    from expo.settingts import (
        DATETIME_FORMAT,
        TIME_FORMAT,
    )

Then, when you need formatted text of the date/time object, you use the date_format function with the object and appropriate format:

    eventinfo['datetime'] = date_format(entry['schedule_event'].starttime, "DATETIME_FORMAT")

To use the formats in templates, you first need to import the formats into the view that is using the template (since it gets passed in), then use the date: tags to specify the appropriate format like this:

      <label class="sched_detail">Time:</label> {{ sched_event.start_time|date:_("DATETIME_FORMAT")}} - {{ sched_event.end_time|date:_("TIME_FORMAT")}}<br>

The template parser is fairly strict about spacing about the | mark, and the underscore is needed to get the parens to parse correctly.
