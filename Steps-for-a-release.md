Here's what I've been doing when I say I'm doing a release.

1 - mark a release to master in git hub.

* https://github.com/bethlakshmi/GBE2/releases
* Draft a new release
* Give a label and a description
* if it's going on test, I mark it pre-release, when it moves to production, I mark it as full release.

2 - Log into webfactional:

TEST: ssh gbeadmin@web489.webfaction.com
PRODUCTION: ssh gbelive@web489.webfaction.com

Passwords and user accounts were sent many ages ago by email.  I will resend to new team members, but please keep info safe offline.

3 - Run the following set of commands:

    cd ~/git-drop
    rm -rf GBE2.old
    mv GBE2 GBE2.old
    git clone https://github.com/bethlakshmi/GBE2.git 

Here is where you should install any packages that have been added in requirements.txt
I have not yet simply run requirements.txt as a defacto part of the install... but it seems like a good idea?

### on TEST ###
    cp -r ~/git-drop/GBE2/expo/ ~/webapps/gbe2016test/

### on LIVE ###
    cp -r ~/git-drop/GBE2/expo/ ~/webapps/gbelive/

### on both test and live ###
    cd ~/webapps/gbe2016test/expo
    python manage.py collectstatic

pause here, say 'yes'

    python manage.py migrate

Read the migration to make sure it worked.

Then smoke testing.  At some point I will elaborate my smoke tests.  It's a combination of a few typical flows, and targeted integration testing specific to the release.
