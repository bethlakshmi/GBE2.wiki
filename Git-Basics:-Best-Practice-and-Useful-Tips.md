This is not definitive. Things may be wrong, but I hope that things which are wrong will be fixed when discovered. 

**Basic git commit flow** to avoid annoying merge messages

    $ git stash   # put your changes aside
    $ git pull    # get most recent changes
    $ pit stash pop  # apply your changes on top of theirs
    // test, test, test
    $ git commit -a  # or git commit <filenames>
    $ git push

**Alternatively**, you can use 

    $ git pull --rebase

which seems to be about the same thing as the stash/pull/pop cycle. (gets recent changes, and applies your changes over them, does not commit the result)

If you make an **erroneous commit**, but have not yet pushed, get rid of it by:

    $ git reset --soft origin/master

This will clear out your commit, but keep your files in place.

If you've made some sort of mess, and **you just want your repo to look like the latest commit**:

    $ git reset --hard origin/master

This will OVERWRITE YOUR CURRENT WORK. Don't do this unless you want your current work to go away. 

