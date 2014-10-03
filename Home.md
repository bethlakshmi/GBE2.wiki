Welcome to the GBE2 wiki!

Some notes. Feel free to impose structure or order if you wish. 

## [Privilege Management] (Privilege Management)

## Requirements discussions
[Volunteer Handling] (Volunteer Handling)

## Server notes

### Update the Live Site for Brown Paper Tickets

There are two tables used for the BPT integration:  "Brown Paper Settings" and "Brown Paper Events".  Each can be modified using the Admin interface.  

The "Brown Paper Settings" contains the authentication information for BPT.  It is equivalent to Scratch's password into BPT, so it should be kept secret.  If the table needs to be cleared, take a copy and update afterwards.

The "Brown Paper Events" is a table listing all of the BPT event IDs that will be used on the website.  New events can be added by updating this list.  Again, if the table needs to be cleared, take a copy and update afterwards.

### Pushing changes to the server
Live Server - [pushing changes](pushing changes) - now that gbeadmin is a live codebase, do this only with consultation with Scratch and Betty.  We should only do for bug fix reasons or major release dates

Test Stacks - [Deploy Stacks ](https://github.com/bethlakshmi/GBE2/wiki/Test-Sites-on-GBEADMIN)- courtesy of Benign Cremator's work with autobuilds.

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

## Team Meetings

Are Thursdays at 10:00 PM EDT, 7:00 PM PDT.

1 617 444 4901
Bridge 483032

This conference bridge will work if Betty is on, it's her bridge.  The moderator code is held by her, so if someone else is moderating, we need a different bridge on an ad hoc basis.

## June 1st goal:

- volunteer form (see volunteer page on wiki)
- ticket sales for attendance related tickets (not act submit)
- registration for site, & make a profile
- suggest a topic for panels, classes (2 text fields - title, description) - no registration
- vendor signup form & payment


**- non-functional**
  - have a test site and a live site in a2hosted
  - process/script that anyone can run to get from Git to test, and Git to production

 


