Welcome to the GBE2 wiki!

## Team Meetings

*1st Thursday of every month @ 10pm: phone conference stand-up.*

1 617 444 4901; code 483032

This conference bridge will work if Betty is on, it's her bridge.  The moderator code is held by her, so if someone else is moderating, we need a different bridge on an ad hoc basis.

*3rd Thursday of every month @ 5:30pm: face-to-face meeting at Akamai*

50 Hampshire St., Cambridge MA.  You'll need to call or text Betty to get into the building.  If you don't have her phone number, please get it from someone.  We're not posting it here.

***

## Some notes. Feel free to impose structure or order if you wish. 

## [Privilege Management] (Privilege Management)

## Requirements discussions
[Volunteer Handling] (Volunteer Handling)

## Server notes

### Update the Live Site for Brown Paper Tickets

There are two tables used for the BPT integration:  "Brown Paper Settings" and "Brown Paper Events".  Each can be modified using the Admin interface.  

The "Brown Paper Settings" contains the authentication information for BPT.  It is equivalent to Scratch's password into BPT, so it should be kept secret.  If the table needs to be cleared, take a copy and update afterwards.

The "Brown Paper Events" is a table listing all of the BPT event IDs that will be used on the website.  New events can be added by updating this list.  Again, if the table needs to be cleared, take a copy and update afterwards.

### Pushing changes to the server
Live Server - [Creating a new website & DB](Creating-a-new-website--&-DB) 

Test Stacks - 
* [Creating a new website & DB](Creating-a-new-website--&-DB) 
* [Sync with live data & media](Sync with live data & media)

### aliases
some aliases are defined:

restart_django restarts django

djangoenv starts the django virtual environment  

$ more ~/.aliases to see the current defs

Also, there is a soft link from ~/django to the django project dir. So when you sign in, 
$ cd django 
will take you to where you want to be

### settings.py on the server
Please do not touch settings.py on the server without checking in with at least Jon and Betty, and do not push changes affecting the expo/expo directory without making sure settings.py is not overwritten. The file on the server is modified, and these changes are not in the repo. (and should not be)

## django shell tricks:
[Resetting user passwords](Resetting user passwords)

[Setup user as admin](Set up user as admin)

## Useful python idioms
[Appending to a list within a dict] (Appending to a list within a dict)

[Uniquifying a list] (Uniquifying a list)



