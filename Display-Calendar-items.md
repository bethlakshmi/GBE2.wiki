# Display Calendar Items

Every item in the Calendar should be displayable.

The item will have both publicly visible info, and info that is only available to staff members (any staff member).

## Public data **always** includes:
* **Title** 
* **Day** - events are not ever more than 1 day long, but they may lap over midnight (ie, run from 11:00 PM to 2:00 AM)
* **Start Hour/minute** - seconds not needed, but may need 15 minute blocks and definitely half hour blocks.
* **Duration** - at least in blocks of half an hour or more, may as well book in minutes.  Longest known event = vendor hall for 8 hours.  Shortest known = 30 minutes.  Average = 60 minutes.
* **Description** - Paragraph or more, ideally with the ability to have some basic formatting (bold, italic) but we can live with text only if needed.  Being able to embed URL links would be nice but not required.

## Public data (depending on item and current state) include:
* **Key contributors** = for classes that's teachers, for shows that's producers & stage managers, for panels the panelists, for volunteer positions the head of staff of that area, etc.  It's not *required*, but often there.  Contributor titles vary depending on event.  Nice to have would be ability to set the title?
  - Also Extended by - [Show Performers in Show](https://github.com/bethlakshmi/GBE2/wiki/Show-performers-in-Show)
  - Also Extended by - [Show Teacher/Panel Bios](https://github.com/bethlakshmi/GBE2/wiki/Show-Teacher-Panelist-Bios)

* **Price and link to buy tickets** - there is often a mapping to the ticketing - event to ticket may be 1 event:n ticket group - where ticket prices increase over time (common for shows), n events to n tickets - where many events are part of one big ticket (conference covers all classes, whole shebang covers everything), or no ticket needed (free! all volunteer events).  Also 1 event may have several different types of tickets active at one time - for example, a show can be attended if you have the show ticket OR the whole shebang.
* **Grid of perfomers** - for shows and shows ONLY - we show a grid of pictures and hover text bios for performers.  This is very intentional and should not be reimagined.  There are a LOT of performers in the show, and showing their images and giving a quick, not-navigational (hoverstate) way to see stuff about them is important.
* **Teacher bios** - for classes/panels - we give bios of the key contributors either on the page or via a navigable link.  
* **Location** - Yes, location is optional.  We may not have booked a room for a class, but we may want to show that the class is booked.  _**SCRATCH**_ - please verify or change this -- let us assume for sanity that a calendar item has only ONE location.  It can be chosen from a static list of locations and is 1 location per event, although 1 location may be used by many events simultaneously.
* **Location detail** - a text field describing more details about the location.  Useful for times when multiple things are going on in one place, or when it's not feasible to make a location (load of the tech crew vehicles occurs in the alley behind the ballroom... we set the location to the ballroom and mention that you should find us in the alley)
* **Materials Fee** - specifically workshops use this - it's a fee paid to the key contributor, not the expo, so it's not in BPT and not treated as a ticket

## Private data:

Private data is never shown to non-staff users.

* Non-critical volunteers (not key contributors) - performers in a rehearsal slot, tech crew in a show, (if we ever implement it--low priority) students who are interested in a class.





**Long term ideas not needed immediately:**
* Items may not always be publicly viewable - there should be a way to identify a group of people that see the event.  In particular - call times are not on the public calendar - they are visible to tech crew, and performers for the given show.  Feature not needed until Act Bid process is complete (last year it was written in November)

