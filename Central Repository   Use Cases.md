This page is a general holding tank for use case writing.  
It started as "Schedule Use Cases" and has grown to "Use cases most focused on 10/22".  Betty put in the needed end delivery dates.  See Google Doc, or get a copy of the schedule for more detailed rollbacks.

**Second draft:**  Betty is building out list of use cases with a focus on 10/22 priority and letting Scratch review and edit.  Cross referenced to to-do list [here](https://docs.google.com/spreadsheets/d/1cGsnlU9MqoqRiWfKsSm1_zsN3NGfj7z8R8g0MzbMOqU/edit#gid=0) in GoogleDocs (if you don't have access, request will get routed to Betty).

# Scheduling Cases
* [Display Calendar Items](https://github.com/bethlakshmi/GBE2/wiki/Display-Calendar-items) - need ASAP - blocker to other work
  - Extended by - [Show Performers in Show](https://github.com/bethlakshmi/GBE2/wiki/Show-performers-in-Show) - Betty - making template and using Shows from model, while waiting for schedule
  - Extended by - [Show Teacher/Panel Bios](https://github.com/bethlakshmi/GBE2/wiki/Show-Teacher-Panelist-Bios)
* [Create/Edit Calendar Items](https://github.com/bethlakshmi/GBE2/wiki/Create-Edit-Calendar-Items) - need ASAP - blocker to other work. - JPK
* Add/remove acts from shows - covered by [Set status of Acts](https://github.com/bethlakshmi/GBE2/wiki/Review-&-Set-Status-of-Acts).  That case can cover this.
* [Schedule Classes & Panels](https://github.com/bethlakshmi/GBE2/wiki/Schedule-Classes) - need November.
* [Display Calendar Grid](https://github.com/bethlakshmi/GBE2/wiki/Display-Calendar-Grid) - need 10/22 - need earlier if it's a blocker to Display Calendar items or Create/Edit calendar items. - BenignCremator
* [List of Items](https://github.com/bethlakshmi/GBE2/wiki/Show-List-of-Items) - show, conference, volunteer, special - Betty can take list template, blocked by schedule items for full implementation.
* [List of Bios for Conference](https://github.com/bethlakshmi/GBE2/wiki/Show-Bios-For-Conference)  Betty can take list template, there will be gap in implementation pending scheduling.
* Assign Runners of Items to Items
* Volunteer for /Assign volunteers to events
* Report on Participation
* [Display Personal Schedule](https://github.com/bethlakshmi/GBE2/wiki/Display-personalized-schedule-commitments)

## Actors & Privileges for scheduling:
Actors in the use case sense.  Not the Theater sense.

* **Schedulers** - have total access to schedules.  They can do any of the use cases above.  We trust schedulers because messing with almost any schedule item is bad.  Schedulers are largely heads of staff, and occasionally assistants.  All heads of staff have the need to schedule volunteer shifts.  Conference Chair schedules class & panels, Scratch schedules a large chunk of the rest.

* **Item Editors** - some people have limited access to edit calendar item content.  **Teachers** - can edit class descriptions and their bios (via personas).  **Moderators** of panels (but not panelists) can do the same.

* **Privileged Viewers** - can see more than the public information but not edit it.  Tech directors and other key stage crew can see: attendees' rehearsal slots; act tech info; performer contact info.  Conference helpers can see teacher contact info.  Anyone in charge of a volunteer shift can see volunteer contact info.  

* **Performers** cast in a show also see call time and have access to select a rehearsal slot.

* **Participants** - most events do not have freely available signup.  **Volunteers** can volunteer for volunteer slots.  **Performers** can sign-up for rehearsal slots.  In both cases there's a # cap to how many can get into a given slot.  Other types of events are paid events, and you have to pay with BPT to be part of the event.  It is low priority to cover the link between ticket buyers and the event in the GBE site, it's easy enough to get from BPT in the mean time.


# Bid, Review, Acceptance Cases:

## Bidding:
* Class bid/edit existing draft - done as implemented, no use case.
* Act bid/edit existing draft - done as implemented, no use case.
* Panel idea bid/edit existing draft - done as implemented
* Vendor bid/edit existing draft - done as implemented, no use case.
* Ad bid/edit existing draft - not this year!
* Art bid/edit existing draft - not this year!
* Costume bid/edit existing draft - 12/1/2014
* **[Volunteer as panelist](https://github.com/bethlakshmi/GBE2/wiki/Volunteer-as-panelist-%28or-teacher%29) - use cases 1 and 2 - before 10/22** Tested - needs Review (Scratch)
* Delete Draft - when time allows, OK to slip to after GBE 2015.

## Review:
* [Review & Accept Classes](https://github.com/bethlakshmi/GBE2/wiki/Review-&-Accept-Classes) - review is done, **Accept needed before 10/22 - ** Tested, needs review (Scratch) - may need refactor with Scheduling.
* [Review and Accept Presenters (classes or panels)](https://github.com/bethlakshmi/GBE2/wiki/Volunteer-as-panelist-%28or-teacher%29) - use case 3 - November,
* [Set Act Status](https://github.com/bethlakshmi/GBE2/wiki/Review-&-Set-Status-of-Acts) - review is has [https://github.com/bethlakshmi/GBE2/issues/110][some minor changes] still to be done, **Accept needed before 10/22 - ** - 1st Draft ready, needs refactor with Scheduling
* **Approve Vendors - ASAP - Use case is in a issue ticket, being worked by JPK.** - Tested, ready for Review (Scratch)
* Approve Ads - not this year
* Approve Costumes - 12/1/2014 - similar thread to vendors?
* Approve Art - not this year

## Actors & Privileges for Bid, Review, and set status (aka Accept):

Each bid type can have up to 3 tiers of control plus the general public.  In general that means:

* **The General Public** - sees nothing until a bid is accepted.  Accepted means someone with a high level of privilege has decided that the bid item is absolutely going to be part of the Expo and therefore we should make the public aware of it.  Almost every acceptance case has a correlated display case.

* **The Submitter** - the person who submitted the bid.  A submitter is able to see their bid.  If the bid allowed drafts, there was a definite deliniation between drafts (which are editable) and submitted bids (which are not editable, but which are viewable).  If it was complex enough to justify a draft, it is complex enough to let them see their bid.  A submitter can only edit his/her own bid and see his/her own submitted bids.

* **Bid Type Review Committee** (optional in some cases) - a hand selected group of people who review certain types of bids.  Right now the types of bids that are reviewed are: classes/panels (aka conference content), and acts - and no other bid type.  They are assigned access discretely, and have access to a special menu.  We can trust them to be capable of using it, and/or asking for help.  They are responsible for reviewing bids of the given type, and providing honest feedback.  They can see each other's feedback.  There is 1 small group for each bid type.  They can see all details of a given bid and persona affiliated with the bid, and some select profile info (contact info, for example).

* **Bid Chairman** - the head of the Bid review committee.  Has all the powers of the committee, and is responsible for a final decision.  Bids without a review committee still have a Bid Chairman.  Right now that's Scandal for conference content, Scratch for everything else, but in the long run, it should be delegatable by bid type.  Bid chairs are the ONLY individuals with the power to approve/drop or otherwise change status of bids and to decide what acts are in what shows.



