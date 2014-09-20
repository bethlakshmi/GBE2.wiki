**Privileges:**  Calendar items can be editable, in their entirety, by all heads of staff and their deputees.  We do not need to worry about cross-area editing, this is a small enough group that people can be trusted not to get crazy with other people’s items.

**Sub-privilege:** There are some sub-cases of restricted permissions that can be considered as separate use cases, if this is easier

1 – Teachers can edit the description of the classes they are teaching.  Teachers are seen as equivalent to each other – if multiple teachers are teaching the class, they can all edit.  Fields they can edit:  Title, Description.  The may NEVER edit any logistic details (time, place, length, materials fee) – if they have editing needs of this type, they will work it out with the class coordinator.  This goes for both master class teachers and conference class teachers.

2 – Moderators of panels/panelists – have NO privilege to edit.  The panelists are often grouped based on the intial premise of the panel, so changing the description will mess with the recruiting in a way that affects the class coordinator.  Moderators do not do their own recruiting… the class coordination team does 90% of panel recruiting.

3 – Performers – may edit NOTHING, NOTHING, NOTHING.  Performers adding and dropping from a show is a big huge deal and should be done by contacting the stage manager or producer with a huge note of apology and much bowing and scraping.

These subprivilege decisions are made based on “type” – the teacher of a “class” or or “master class” may edit as per #1.

**Editing flow:**

1 – The staff member goes to the special menu and selects the edit calendar item menu (or similar name)

2 – The staff member is presented with a list of choices, (alphabetized by title?)
Strong nice to have: a sortable table on all columns
Even nicer (but less strong):  a sortable filterable table

3 – Table must include:
-	Title (not unique)
-	Location
-	Date/Time
-	Duration (nice to have)
-	Type

4 – Staff member selects the title of the event s/he wants to edit.

5 – Staff member gets a details screen of all event details including both the public and private data listed on Display Calendar Item.

6 – Staff member can change any flat details EXCEPT – reference index # of item, last updated timestamp (should be displayed, though), last updating user (should be saved with commit and displayed for ease of use).

7 – Staff member can add and delete the “key contributors” – who are identified by persona, troupe, combo – not by profile (user may hold more than 1 of these).  # of key contributors can be 0 for an event that is not yet staffed (we announce fashion show and art show and panels before we have key contributors identified)

8 – If it’s easy (I think it should be easy) – the user can pick from a list of “key contributor” options (ie, teacher, panelist, moderator, etc).  There can be multiple groups of key contributors.  It is 1 item to n types of contributors with n # of people in the contributor list.  We don’t have to enforce uniqueness (if there is 1 person in two groups, that’s fine… we can ask that staff be smart).

Cases:
-	panels – have moderator (1), and panelists (many)
-	shows – have stage manager (1), tech staff (not public, many and many roles), performers (many)
-	classes – have main teacher(s) and assistant teacher(s) – we’ve more often had co-teachers than main/assistant but we’ve had main assistant relationships a few rare times.

9 – The choice to show or not show a contributor type is not part of this flow.  Contributor type should be a fixed list with display on/off hidden elsewhere (hard coding is not ideal, but we could easily put it in a table or something that is used only by Scratch or Betty)

(thought - volunteer add/remove is not part of this flow)

10 – The staff member makes all choices and saves/submits the form.

11 – The form commits the data providing values are legal.  Default to unrestricted unless it’s just crazy illegal (negative experience, negative workshop fee).  Specific things to check:
-	If any key contributor or volunteer has a schedule conflict, create a warning, but do not halt commit.
-	If item is held in same place and time and as another event, create a warning, do not halt commit.
-	(SCRATCH?) do we have to care about being outside the time of the expo.  Intercon had a specific time frame that limited you.  I don’t see a need for that, I think we can expect staff to be smart… but if we want to set a time, I suggest we make “outside of time bounds” a warning, not a block (you will inevitably want to make something outside of this time)


12 – Updates appear immediately on other use cases.

**Alternate paths:**

_Deletion_ – 
Step 10 – instead of submitting, there is a secondary button for delete.  It deletes the event.

12 – (thinking out loud) – it really deletes.   REALLY, REALLY.  I thought about a recoverable option, but then realized that we’d have business logic all over the place as people are committed to events, and that is a pain to keep implemented.

_Teacher edit (don't need 10/22) – _

1 – teacher gets a listing of classes they are teaching on their personal pane
2 – teacher selects an edit list for the class
3 – teacher can edit only the teacher –allowed fields.

