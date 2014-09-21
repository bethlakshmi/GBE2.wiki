# Display Calendar Items

Every item in the Calendar should be displayable.  The default state for a calendar item is displayed (it shows up in a calendar), but any item should also have the option to be made "hidden" (does not show up in Calendar).  _See note at bottom of page_

The item will have both publicly visible info, and info that is only available to staff members (any staff member).

## Public data **always** includes:
* **Title** 
* **Day**: Events are not ever more than 1 day long, but they may lap over midnight (ie, run from 11:00 PM to 2:00 AM).  Days are Thursday, Friday, Saturday, and Sunday.
* **Start Hour/minute**: Definitely need to be specify at least half-hour blocks.  15 minute intervals would be all right too.  Individual minutes and seconds are not needed.
* **Duration**: Can be specified in at least in blocks of half an hour or more, may as well book in minutes (i.e., 1 block = 30 minutes, 2 blocks = 60 minutes, etc.).  Longest known event = vendor hall for 8 hours.  Shortest known = 30 minutes.  Average = 60 minutes.
* **Description**: Paragraph or more, ideally with the ability to have some basic formatting (bold, italic) but we can live with text only if needed.  Being able to embed URL links would be nice but not required.

## Public data (depending on item and current state) *may* include:
* **Key contributors**: For classes, that's teachers; for shows, that's producers & stage managers; for panels, the panelists; for volunteer positions, the head of staff of that area, etc.  It's not _required_, but often there.  Contributor titles vary depending on event.  _Nice to have_ Ability to set the title for an individual (i.e., "Moderator: Jane Smith"; "Shift Head: John Smith").
  - Also Extended by [Show Performers in Show](https://github.com/bethlakshmi/GBE2/wiki/Show-performers-in-Show)
  - Also Extended by [Show Teacher/Panel Bios](https://github.com/bethlakshmi/GBE2/wiki/Show-Teacher-Panelist-Bios)

* **Price and link to buy tickets**: There is often a mapping from an event to the ticketing.  This may be 1:1 or 1 event:n ticket _group_, where ticket prices increase over time (common for shows); n events to n tickets, where many events are part of one big ticket (conference covers all classes, Whole shebang covers everything except Master Classes, etc.); no ticket purchase required, but registration is still required needed (all volunteer events).  Also 1 event may have several different types of tickets active at one time.  For example, to get into the _Rhinestone Revue_ you need either a ticket to that particular show **or** the Whole Shebang.
* **Grid of performers**: For shows, we show a grid of pictures and hover text bios for performers.  This is very intentional and should not be reimagined.  There are a LOT of performers in the show, and showing their images and giving a quick, not-navigational (hoverstate) way to see stuff about them is important.
* **Teacher bios**: For classes/panels we give bios of the key contributors either on the page or via a navigable link.  
* **Location**: Location is _optional_.  We may not have booked a room for a class, but we may want to display the class on the list of classes.  Any given calendar item has only **one** location, which is chosen from a static list of locations.  Any location may be used by many events simultaneously.
* **Location Notes**: a text field describing more details about the location.  Useful for times when multiple things are going on in one place, or when it's not feasible to make a location (i.e, load of the tech crew vehicles occurs in the alley behind the ballroom; the creator would set the location to "Ballroom" and mention that you should find us in the alley)
* **Materials Fee**: Specifically for use with workshops and classes.  It's a fee paid directly to the key contributor in person in the class.  Since it's not collected by our through The Expo, it's not in BPT and not treated as a ticket

## Private data:

Private data is never shown to non-staff users.

* Non-critical volunteers (not key contributors): Examples: Performers in a rehearsal slot; tech crew in a show; (and -- if we ever implement this feature (it's low priority -- students who are interested in a class).





**Long term ideas not needed immediately:**
* Items may not always be publicly viewable - there should be a way to identify a group of people that see the event.  In particular, call times are not on the public calendar.  They are visible to tech crew and performers for the given show.  Feature not needed until Act Bid process is complete (last year it was written in November)

