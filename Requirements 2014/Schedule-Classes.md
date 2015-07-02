**Precondition**:  Class has been accepted during class review.  That means the class already shows up on the class list, and the teacher’s bio is already shown on the bio list.

**Actions**:

1.	Class scheduler chooses to create a new class.
2.	Class scheduler picks from a list of accepted classes.  
a.	All accepted classes are chooseable, the same class can be booked more than once.
3.	Class bid provides:
a.	_Class title_ – shown publicly, required
b.	_The description_ – shown publicly, required
c.	_Class type_ (lecture, movement, workshop) – shown publicly, required
d.	_Class fee_ – shown publicly, not required
e.	_The teacher(s) – bios_ shown publicy, not required (if we have a teacher bail, we may keep the class and find a replacement)
f.	_Floor/setup preference_, not required
g.	_Additional notes (things needed?)_, not required.
4.	Class scheduler must be able to edit all items listed above.  
a.	That includes a way to get to the teacher bios.  It doesn't have to be on the same page - a link to a popup or secondary page for bio edit is OK - but many submitters could not pass a spelling or grammar test, and we need a way to edit.  
b.	_**Question**_ – should classes share data so that if one iteration of a class is edited, they are all edited?
5.	Class scheduler picks room from set list of rooms
6.	Class scheduler picks time & day
7.	Class scheduler submits choices.
8.	System tests whether the room is overbooked (another event item is in this space at any point while the class is happening).  System throws an FYI warning, but commits the changes and returns to working page.
a.	If conflict - System tells the scheduler the title of the overlapping event and the start time & duration.  If there are multiple conflicts, all are listed.
9.	System tests whether the teacher(s) are overbooked.  System throws an FYI warning, but commits the changes and returns to working page.’
a.	If conflict – System tells the scheduler the title of the overlapping event, the effected teacher, the start time and the duration.  If there are multiple conflicts all are listed.
b.	If 8-a and 9-a both occur, then show all conflicts… do whatever is easiest (mult. Popups, one error message, whatever)
c.	Save the class, but return to working page.
10.	If no 8 or 9, then go back to main scheduling menu and report success.

**Actor** - a class scheduler is someone with the scheduling permission.  Primarily this is Scandal, the Class Coordinator, but it's OK to provide this to anyone with scheduling permission