NOTE:  This only works if we continue to fix and revise relative URLs.  This structure has many advantages - test sites are only the most obvious.  Success depends upon how your write your URLs.  If you hardcode them, it turns out that there is no flexibilty.  Hardcoded URL's are hardcoded, and there is no rewrite facility to rewrite them (though we think there should be).

If however, your wrote namespace URLs, then it all works perfectly. Look at the url-reformat branch, or in the hunter-dev stack, particularly the urlconfs and the templates.

# How to Deploy a Stack

The deploy script is available as a command, deploy.py.  BETTY - could only use it in the bin directory:

` cd ~/bin`
` ./deploy.py `

Running the script without options gives a list of commands, and the plan is to extend that to include the options as well.  Unfortunately, there are a bunch of boilerplate functions in there, so anything labeled "not complete" currently does not work.  The command line then has a command, a stack that it is working upon, and some number of key/value pairs as options.  In other words:

` ./deploy.py command target-stack other-stuff`

So the command to create a standard stack named some-test using the GBE2 code base with the url-reformat changes would be:

` deploy.py create_stack _some-test_ git_url https://github.com/behlakshmi/GBE2 branch _url-format_`

You would then go to:

` cd /home/gbeadmin/webapps/gbetest/deploy/stack/_some-test_`

and find your code, installed, with some bootstrap options and a wsgi config.  Unfortunately, to get the wsgi config running, you need to copy the wsgi.conf file it prepares to the Apache conf dir:

` cp /home/gbeadmin/webapps/gbetest/deploy/tmp/wsgi.conf /home/gbeadmin/webapps/gbetest/apache2/conf`

Also, you need to set the LOGIN REDIRECT in settings.py so that login will take you back to the site.  For any stack, to get login working, sync settings.py (in expo/expo), and edit the line:

` cd /home/gbeadmin/webapps/gbetest/deploy/stack/_some-test_/expo/expo
vi settings.py`

LOGIN_REDIRECT_URL = '/'

to be

LOGIN_REDIRECT_URL = '/deploy_stack/_some-test_/'

and restart Apache with _restartgbe_.  

Next- make a db - the easy way is to use SQLLite:

`cd /home/gbeadmin/webapps/gbetest/deploy/stack/_some-test_``
`./manage.py syncdb`

And sync the permissions settings:

?Jon, I know it's gbe_utilities.py rebuild_privileges - but I can't get the syntax for the command....???

Then your stack should appear at:

**http://gbeadmin.webfactional.com/deploy_stack/_some-test_**

BenignCremator have a plan to add get it to copy the config in and restart Apache once some of the other problems are sorted out.

Branch is optional, and without it, the script clones the main branch. Instead of git_url, you can just put git in as an option, then it will use the git url in the config file, which is for GBE2.

# Stacks and User Login

A working stack will allow you to create users.  Newly created user accounts can login, browse around and do stuff, but once they logout, it's hard to login.

Due to a bug in how django login code (not ours, provided by django), the normal login process does not work on a stack.  It *does* work on any instance that is hosted directly off a DNS.  WORKAROUND = Login to the /admin/ of the stack:

http://gbeadmin.webfactional.com/deploy_stack/_some-test_/admin/



# Other Stack Commands

The command **delete_stack** [stack name] deletes all files associated with a stack, including its config file, but not the wsgi config file (that is a pending bug fix).  

**sync_db** [stack name] syncs the db, and accepts the option 'no input'.  

There is also **import_db** and **export_db**, which both take a stack name, and the filename option.  The filename options imports or exports to/from:

_/home/gbeadmin/webapps/gbetest/deploy/save_

and need the bare filename with extension to work.  Another current bug is that the script does not accept a file path and does not detect and append the extensions.  JSON works, while XML and YAML have not been tested yet.

There is currently a lack of certain bug testing, and testing for all necessary options before starting to change files, so you can see a fair number of tracebacks, but otherwise it is working, and for a couple of things is easier then the equiv hand process.

That is it in a nutshell.  Ask me if you have any further questions, and I hope that helps.
