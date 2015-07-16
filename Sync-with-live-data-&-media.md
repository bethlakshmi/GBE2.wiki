1. Dump the data - I used the GUI by logging into my.webfactional.com, but this process may work:

    https://docs.webfaction.com/user-guide/moving.html#copy-database-records

2. Tar the files - I made tars for gbelivestatic, and gbelivemedia - the layer below each directory.  I trusted that I’d get the code from github directly, so that I wasn’t copying any passwords from high security (live) to lower security (test).  Then zip the tars into one zip file.

3.  Dump all tables in the DB.

4. Import the data to the DB (again, I used the gui)

5. scp the tars over - also explained here:

    https://docs.webfaction.com/user-guide/moving.html#copy-database-records