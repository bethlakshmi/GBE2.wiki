**Note:  Scratch did review and edit. There is a Q&A from Scratch and Betty here where they reach agreement.  Ready for development.  Final copy.**

**Privileges:**  Calendar items can be editable, in their entirety, by all heads of staff and their deputees.  We do not need to worry about cross-area editing, this is a small enough group that people can be trusted not to get crazy with other people’s items.

**Sub-privilege:** There are some sub-cases of restricted permissions that can be considered as separate use cases, if this is easier

1 – **Teachers** can edit the **description** or **title** of the classes they are teaching.  Teachers are seen as equivalent to each other; if multiple teachers are teaching the class, they can all edit.  Fields they can edit:  Title, Description.  The may NEVER edit any logistic details (time, place, length, materials fee). If they have editing needs of this type, they will work it out with the class coordinator.  This goes for both Master Class teachers and Conference class teachers.

2 – **Moderators** (people who lead panels) and **panelists** have **no** privilege to edit _any_ fields.  Panels are created by the Class Coordinator and panelists are recruited based on the initial premise of the panel, so anyone other than the Class Coordinator changing the description will screw things up.  Moderators do not approve their own panelists. They may recommend a panelist to the Class coordinator or urge someone to apply to sit on the panel, but those communications are not handled by the Expo site.

3 – **Performers** may edit NOTHING, NOTHING, NOTHING in this arena.  Performers adding and dropping from a show is a big huge deal and should be done by contacting the Stage Manager or Producer with a huge note of apology and much bowing and scraping.

These subprivilege decisions are made based on “type” – the teacher of a “class” or or “master class” may edit as per #1.

**Editing flow:**

1 – The staff member/editor goes to the special menu and selects the _Edit Calendar Item_ menu

2 – The editor is presented with a list of choices, (alphabetized by title?)
Strong nice to have: a sortable table on all columns
Even nicer (but less strong):  a sortable filterable table

3 – Table must include:
-	Title (not unique)
-	Location
-	Date/Time - Date pick = weekday (not date, i.e. - Friday, Saturday, Sunday), Time is HH:mm
-	Duration (nice to have) - want it editable (edit in gbe_Event) - agreed: all scheduled instances of event have the same duration.
-	Type - class, panel, show, etc.

4 – Editor selects the Title of the event s/he wants to edit.

5 – Editor gets a screen of all event details, including both the public and private data listed on _Display Calendar Item_.

6 – Editor can change any flat details **EXCEPT**: reference index # of item; last updated timestamp (should be displayed, though); last updating user (should be saved with commit and displayed for ease of use).

7 – Editor can add and delete the “key contributors”, who are identified by persona, troupe, combo (but not by profile since a user may hold more than 1 of these).  # of key contributors can be 0 for an event that is not yet staffed; we announce Fashion Show, COstume Display, Art Show, and panels before we have key contributors identified

8 – If it’s easy (and I think it should be easy), the editor can pick from a list of “key contributor” options (i.e., teacher, panelist, moderator, etc.).  There can be multiple groups of key contributors.  It is 1 item to n types of contributors with n # of people in the contributor list.  We don’t have to enforce uniqueness (if there is 1 person in two groups, that’s fine… we can ask that staff be smart).

### Cases:
* _panels_ – have moderator (1), and panelists (multiple)
* _shows_ – have stage manager (1), tech staff (not public, multiple and multiple roles), performers (multiple)
* _classes_ – have main teacher(s) and assistant teacher(s). We've more often had co-teachers than main/assistant but we've had main assistant relationships a few rare times.
**BETTY** Isn't that last case (multiple teachers) exactly the situation that "Combos" was created to address?
**BETTY ANSWER** Yes - so if a teacher is part of the combo that is teaching the class they can edit, or if the teacher is the one person (persona) teaching the class, s/he can edit.

N.B.: The choice to show or not show a contributor type is **not** part of this flow.  Contributor type should be a fixed list with display on/off hidden elsewhere (hard coding is not ideal, but we could easily put it in a table or something that is used only by Scratch or Betty)

(thought - volunteer add/remove is not part of this flow)

9 – The editor makes all choices and _saves/submits_ the form using a save or submit button.

10 – The form commits the data providing values are legal.  Default to unrestricted unless it’s just crazy illegal (negative experience, negative workshop fee).  Specific things to check:
* If any key contributor or volunteer has a schedule conflict, create a warning, but do **not** halt commit (people are often effectively in two places at once).
* If item is held in same place and time and as another event, create a warning, do not halt commit (for example, we have multiple events overlapping in the Vendor Hall).
* The core hours of The Expo are Thursday (2/19/2015) at noon to Monday (2/23/2015) at noon.  If an item is scheduled outside this time, throw a warning, but do not halt the commit.


11 – Updates appear immediately on other use cases.

**Alternate paths:**

_Deletion_  
Step 9: instead of submitting, there is a secondary button for delete.  If an editor attempts to delete an event, they get a confirmation request ("Warning: You are about to delete this event.  This is not recoverable.").  If the editor confirms, the that incident of the event (that is, the event with that name, time, and location) is completely deleted and cannot be recovered.*  For example, if you delete a volunteer event called "Registration" which has the location "Reg Desk" and takes place from 8:00 a.m. to 12:00 p.m. on Saturday, Feb. 21, 2015, than _only_ that single 4-hour event is deleted.  No other registration shift is effected.

*-Scratch thought about a recoverable option, but then realized that we’d have business logic all over the place as people are committed to events, and that is a pain to keep implemented.  **FROM BETTY ** - please no recovery option.  The 'pain to keep implemented' is absolutely right, and very big.

_Teacher edit (don't need 10/22)_

1 – teacher gets a listing of classes they are teaching on their personal pane
2 – teacher selects an edit list for the class
3 – teacher can edit only the teacher–allowed fields (see above)

