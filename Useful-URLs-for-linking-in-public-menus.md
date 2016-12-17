# BIDDING Paths	
<table>
<tr>
<td>Create Class</td><td>/class/create</td>
</tr>
<tr>
<td>Create Act</td><td>/act/create/</td>
</tr>
<tr>
<td>Vendor Bid</td><td>/vendor/create/</td>
</tr>
<tr>
<td>Panelist Bid</td><td>/conference/volunteer/</td>
</tr>
<tr>
<td>Class Idea</td><td>/class/propose</td>
</tr>
<tr>
<td>Volunteer</td><td>/volunteer/bid/</td>
</tr>
<tr>
<td>Costume Bid</td><td>/costume/create/</td>
</tr>
</table>
	
# EVENT LISTING Paths	
<table>
<tr>
<td>All Events for a conference</td><td>/scheduler/view_list/?conference=GBE2016</td>
</tr>
<tr>
<td>Special Events</td><td>/scheduler/view_list/Special?conference=GBE2016</td>
</tr>
<tr>
<td>Conference Classes</td><td>/scheduler/view_list/Class?conference=GBE2016</td>
</tr>
<tr>
<td>Shows</td><td>/scheduler/view_list/Show?conference=GBE2016</td>
</tr>
</table>

The "GBE2016" is the slug for the conference.  Slugs can be set in the Admin pages, each conference has a slug.  So, if you want GBE 2015, it's "GBE2015" unless someone changes the slug.
	
# CALENDAR Paths	
/scheduler/<_event type_>/<_day of week_>

- **event type:**  One of the following words:
  - Show = All shows, and special events - everything that is not a conference class and not a volunteer opportunity
  - Class = conference classes
  - Volunteer Opportunity = yes, with a space in it - the volunteer opportunities
  - Special Event = yes, with a space - special events, no shows
  - All - everything for that day
- **day of week:** Full word for day of week, with capital - i.e., Saturday, Sunday, etc.

## Privileged Calendar paths

/scheduler/export_calendar/?[conference=<_conference slug_>;][event_types=<_event type_>;][cal_format=<_calendar_format_>;][day=<_day of week_>]

- **conference slug:** = the slug for the conference, ie 'gbe2016', but also by default it's the current conference
- **event type:**  One of the following words, default = 'All':
  - Show = All shows, and special events - everything that is not a conference class and not a volunteer opportunity
  - Class = conference classes
  - others are TBD
  - All - everything for that day 
- **calendar_format** = 
  - gbook = Guidebook CSV template style - should import to Guidebook verbatim
  - ical = iCalendar format - can be imported to icalendar
- day of week = as in 'Saturday', or 'Sunday' - gets events only for that day




# OTHER Paths	
<table>
<tr>
<td>Fashion Faire</td><td>/fashion_faire/</td>
</tr>
<tr>
<td>ticket lists</td><td>/ticketing</td>
</tr>
</table>