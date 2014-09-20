... in progress... -- Betty

# Summary:

A panel or class that comes from an idea, but not a prepared submission from a single teacher goes through a series of stages, each of which have a use case.  The overall workflow is:

1. (already completed) - an idea is submitted via "I want to... suggest a class or panel"
2. Use Case 1 - setup items for volunteering - the class coordinator decided what is worth offering up for volunteer presenters.  Not every idea is a good one - ideas may be redundant with planned & staffed classes, they may simply be horrible, or they may need editing prior to submission.
3. Use Case 2 - Volunteer to present - curated ideas from Use Case 1 are shown to the general public to solicit volunteers.
4. Use Case 3 - Review Volunteers - The coordinator makes a choice and any chosen classes or panels go into scheduling like regular classes panels.
5. Scheduling - [Schedule a Class](https://github.com/bethlakshmi/GBE2/wiki/Schedule-Classes) covers the scheduling part of this intake process.

***


## Use Case 1 - setup items for volunteering

**Precondition**:

There must be at least one proposed class or panel.  (from - Menu: I want to... suggest a class or panel)
This can come from anyone.

**Actions:**

1. Class Coordinator (can be identified as Class Review Chairperson - see class bid approve) goes to Special -> Review Proposals
2. Class Coordinator sees all elements in the review table - email of submitter, title, description, type
3. There is no "review" link as with other bids
4. There is a way to choose and display an item.  This can be a link for each row or a checkbox and button.
5. When the user chooses to display the item, it is displayed on the volunteer to present page (see below).
 - There is a display checkbox in the model already - hopefully there is nothing else it does right now (haven't seen anything)

**Ending state:**
- A class or panel becomes available in the volunteer to present use case (below)

**General assumptions:**

- Scandal will probably write most ideas in herself, so will not need to edit much.
- The Admin view for http://gbeadmin.webfactional.com/admin/gbe/classproposal/ is sufficent for now, and could be made available to Scandal for editing if needed.


***


## Use Case 2 - Volunteer to present

**Precondition** 
 - at least 1 class or panel has made it through Use Case 1 - setup items for volunteering
 - Volunteer is any user with a login & profile

**Actions:**
1. Potential volunteer selects "I want to... volunteer to present"
 - if volunteer is not logged in they are prompted to login or create an account and profile
 - if volunteer does not have a persona, the first step they are asked is to make a persona (existing persona form)

2. Volunteer is presented with a list of proposed classes and panels.  Each entry shows:
 - the title
 - the description
 - where it is a class or a panel

3. Volunteer may select any number of items to offer to present for.

4. If the item is a panel, volunteer chooses whether they want to moderate, be a panelist or both.  Default is NONE so they are forced to choose.  If they leave it at none, we offer an error and don't allow submit.
 - If the item is a class, there is no option - they are teaching the class.  This can be indicated with static text in place of a moderator/panelist choice.

5. Volunteer is given the option (not required) to give us additional details on why they'd be great.

6. When 3-5 are done for all desired items - the volunteer chooses to submit their offer to present.

7. user is returned to home page

**Ending State:**
- a review alert comes up for the class coordinator (not the committee).
- the submission is shown in the Review Volunteers page 
- the submitter MAY submit again.  We don't need to worry about 1 user offering over and over again.
- (low priority) the user gets a "view submission" sidebar item showing what the volunteered for


***


## Use Case 3 - Review Volunteers

**Precondition:** User is Class coordinator (Class Chairperson), user is logged in, there is at least one person offering to present.

1. Coordinator chooses Special -> Review Presenters

2. Coordinator gets a list, organized per displayed class/panel (use case 1)

3. The list shows a summary of who has volunteered for what.
   - Summary includes the persona name of the person (not the profile name)
   - Summary includes what they volunteered for (teacher, panelist, moderator)

4. The list is selectable to drill into a specific class/panel.

5. When selected, the class/panel detail shows:
  - Class/panel info - from use case 1 - title, description, type
  - Table of presenters, sorted by type (moderator/panelist, or teacher)
  - Table includes:
     - persona details (all of them)
     - type of offer (moderator/panelist)
     - additional info provided for why the submitter would be great for this specific class/panel.

6. The Coordinator may choose to:
  -  turn off the display of the class/panel - display in proposal is turned off, and item no longer appears in volunteer list, nothing changes in its state otherwise 
  -  choose to accept class/panel and presenter 
  -  cancel

7. If the coordinator chose to accept the class/panel, there is a way to:
 - if the item is a class - choose a set of teachers (can have more than 1)
 - if the item is a panel - choose a single moderator and a list of panelists
 - either choice can be empty
 - choices are limited to the set of people who volunteered.

**Ending state:**
- coordinator returns to item 2
- if class/panel is accepted - it enters the scheduling system the same way that [Review and Accept Classes](https://github.com/bethlakshmi/GBE2/wiki/Review-&-Accept-Classes) does.  It's a schedule item, shown on the conference item list, with the bios of the moderator/panelist(s)/teacher(s) that are selected in 7a, it's eligible for scheduling.


