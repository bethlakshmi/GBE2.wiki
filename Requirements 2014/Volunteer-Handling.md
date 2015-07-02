## The Potential Volunteer's Perspective:

The volunteering process is in three parts, when viewed from the potential volunteer's perspective:

0) They start on the Unrestricted site where there are descriptions of the various tasks and a general discussion of what it means to be a volunteer.  From there, they continue to the Restricted side.

1) In order to volunteer, someone must be registered.  They submit an _Offer to be a Volunteer_.  The offer collects some basic data on the potential volunteers skills, availabilities, and preferences.  _Detailed below_

2) After the form is successfully submitted, there is an acknowledgement message.  This could either be emailed to them or just an exit screen.  The jist of the message is 'Thanks for volunteering.  The Volunteer Coordinator is going to see what we have that matches your availability, skills, and interests, and we'll get back to you in X to Y days".

2a) We email a copy of the submitted form to the submitter for their records (_optional_)

3) Some time later, the volunteer gets a message saying they've been assigned to one or more shifts and to check their personal home page for details.  If there is a conflict or they need to reschedule, please contact the appropriate department head (listed with the volunteer shift) and the Volunteer Coordinator.  **N.B.** Volunteers do not have to approve (or "opt in") their shifts.  The assumption is we've assigned them to something that they like, are qualified for, and which fits their schedule preferences.

**A volunteer cannot 'unsubscribe' from a shift.  Like performers, they need to contact a manager to get out of a shift once they've been assigned to one.**

##Detail: The _Offer to be a Volunteer_ Form:

The information gathered is:

**Question 1** Name & contact info <BR />
**Answer 1** (identity from user profile)

**Question 2** On-site phone number _if different from profile_ <BR />
**Answer 2** Phone number field; _optional_

**Question 3** Are you staying at the hotel?<BR />
**Answer 3**  _radio buttons_ **yes/no**

**Question 4** How many shifts do you want to work (shifts are typically 4-5 hours long)? <BR />
**Answer 4** _pulldown menu_: 1 to 8 shifts.

**Question 5** When are you available to work? Check as many as apply. _Morning_ is generally 8:00 a.m. to 1 p.m.; _Afternoon_ is noon until about 5:00 p.m.; _Night_ is around 5:00 p.m. until 11:00 p.m.; and _Late Night_ is generally 10:00 p.m. until 2:00 a.m.<BR />
**Answer 5** _check boxes_; **options:** 
* Thursday afternoon;
* Thursday night;
* Thursday late night; 
* Friday morning; 
* Friday afternoon; 
* Friday night; 
* Friday late night; 
* Saturday morning; 
* Saturday afternoon; 
* Saturday night; 
* Saturday late night; 
* Sunday morning; 
* Sunday afternoon; 
* Sunday night; 
* Strike Crew; 
* Monday morning

**Question 6** What areas interest you in particular (check up to 4)? <BR />
**Answer 6** _check boxes_; **options:**  
* Registration/Information; 
* Security/Usher; 
* Stage crew; 
* Stage Management; 
* Conference Staff; 
* Tech crew (lighting or sound); 
* Vendor room/Merch table; 
* Costume Exhibit; 
* Art Show

**Question 7** Are there any events you do **not** wish to volunteer during? <BR />
**Answer 7** _Open text field_

**Question 8** Are you interested in helping with pre-event tasks (promotion, outreach, sponsorships, sales, tech readiness)? <BR />
**Answer 8** _radio buttons_ **yes/no**

**Question 9** <BR />
**Answer 9** Tell us a little about your background and experience.  Please let us know about any skills that you have which might help us decide where to assign you. _Open text field_

BB - all of this is done now.

## The Volunteer Coordinator's Perspective:

The Volunteer Coordinator gets two notifications when an _Offer to be a Volunteer_ Form has been successfully submitted:
_* An copy of the completed form is emailed to a specified address at the time of completion_
_* Whenever the Volunteer Coordinator logs in, he will see "You have new volunteers" on his personal home page._

The Volunteer Coordinator has the following options to respond to the submitted form:
BB - all this needs to be done.
* Delete it (useful for incomplete, garbage, bogus, or duplicate forms)
* Edit it (go in and change the answers as though the Volunteer Coordinator is the original submitter)
* Contact the potential volunteer (this is done through email and does not require additional functionality from the site)

All of the forms are displayed on a single privileged page in a basic spreadsheet format: <BR />

Name / Email / Hotel? / # of Shifts Desired / Availability / Interests / Conflicts / Pre-event? / Bio / Comments<BR />

My suggestion is that there are radio buttons at the beginning (left end) of every entry.  The Volunteer Coordinator can select an individual line item and then select one of two buttons at the top of the page: **Edit** or **Delete**

##Seeing the Volunteer List
We need to create a privilege setting that allows a user to see and comment on the Volunteer list (Volunteer Reviewers).  Once this is done, Scratch can figure out who gets this privilege.  Off the top of my head, it's department heads, so:
* Registration (Betty)
* Security (Seth)
* Conference (Scandal)
* Stage Crew (stage managers)
* Lighting Crew (Hunter)
* Audio Crew (Mike Bergman)
* Scratch
* Volunteer Coordinator (TBD)
_NEW_ * Vendor Room (TBD)
_BB_ - Do we want to add "Drop-in Classes" here? Mina pretty much manages her own staffing needs.


_This is list is for reference only_ The **action item** is to create a privilege that, once assigned to a user, allows that user to see and comment upon any given volunteer.

##Assigning Volunteers to Shifts
A volunteer shift is a type of event.  The ability to create a Volunteer Shift is a privileged operation which can be assigned to any user through the use of the 'Assign Privilege' functionality.

Volunteer shifts have the following attributes:

* **Title** Very short title for the shift (i.e., "Usher", "Follow Spot Operator", or "Vendor Liaison")
* **Description** Longer, punchier, description of what the shift entails, including any requirements i.e., "Theater Tech experience strongly suggested" or "You must attend a 30 minute training session on Friday at 2 p.m.")
* **Date** calendar date.  A pop-up calendar would be cool, but anything that let's us get the date in here in a consistent fashion is fine.  We'll be scheduling people from Thursday (Feb 19, 2015) through Monday (Feb 23, 2015), but I think we should be able to schedule any date we want so people can ultimately use this for things like pre-event gatherings.
* **Start Time** I prefer A.M./P.M. to military time.  If we want, this can be a pulldown menu with times on the half-hour.
* **Duration** in hours with the ability to recognize and understand 1/2 hours as decimals (i.e., if I put in "2" it knows that the end time is two hours from the start time.  If I enter "3.5" it knows the end time is three and one half hours from the start time).  This can be a simple text field or a pulldown menu with whole and half increments from 0.5 to 8.0 inclusive (i.e., 0.5; 1; 1.5; 2; 2.5; 3 ... 7; 7.5; 8)
* **Location** I'm happy to have this be a pulldown menu so we can standardize terminology and spelling, but I'm concerned that I won't be able to give a comprehensive list in advance.  Unforeseen things come up for volunteer shifts.  Off the top of my head, the list is: _Classrooms; Crispus Attucks; Haym Solomon; Main Theater; Merch Table; Registration Desk; Paul Revere; Pool; Vendor Hall_ some of these could be omitted for ease of use (i.e., the "Merch Table" is in the "Vendor Hall"; both "Crispus Attucks" and "Haym Solomon" are a subset of "Classrooms"). 
_* **Max. Volunteers** The most number of users who can be assigned to this shift.  There should be an easy, visual way, to quickly tell which shifts are full when looking at the schedule (I'd suggest the text is greyed out).  **If the Volunteer Coordinator tries to assign a volunteer to a shift that is already full** he gets a warning which says "This shift is already full.  Are you sure you want to assign this person?" with an "OK" and a "Cancel" button.  "OK" will assign the user to the shift over the maximum; "Cancel" will abort the process._

BB- the challenge is this Max Volunteers - we don't have a field for that right now.

_More to come_

Once created, the volunteer shift should appear on the **Schedule** and should be visible to anyone (registered or not), but there should be no way for a user to sign themselves up for it.  All users must be assigned to Volunteer Shifts by the Volunteer Coordinator.  
***

_Still to Do:_ Figure out how the VC assigns volunteers to individual shifts.