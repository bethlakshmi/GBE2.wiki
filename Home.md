Welcome to the GBE2 wiki!

Some notes. Feel free to impose structure or order if you wish. 

## Requirements discussions
[Volunteer Handling] (Requirements:Volunteer Handling)

## Server notes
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
