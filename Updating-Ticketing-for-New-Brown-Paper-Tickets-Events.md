Here are the technical steps for updating the ticketing part of the GBE website for a new event created on brown paper tickets.

1)  Obtain the 6 digit event number for the BPT event.  You can typically see this by navigating to the event itself on BPT and looking at the URL.  The format is 

http://www.brownpapertickets.com/event/XXXXXX

where XXXXXX is the six digit numeric event id.

2)  Open the Admin interface for the GBE website, and navigate to Ticketing -> Brown Paper Events.  You should see a list of existing BPT event ids.

3)  Add a row to the database.  Insert the event ID as indicated.  Check the appropriate box if the event will be used for vendor submission or act submission.

4)  Save the changes.

5)  Navigate to the GBE public website and log in if needed.

6)  Go to Special -> Ticket Items.

7)  There is a button on this page named "Syncronize With Brown Paper Tickets"  at the bottom.  Click it.

8)  The new tickets should show up.  Transactions will be imported automatically.

-Marcus

  