# Ticketing Workflow for Act (and Vendor) Submission Fees
(additions from Betty based on the fact that we need this for Act & Vendor)

The act submission fee process for the GBE website is based on the idea that the performer must go through and purchase an act submittal fee ticket on the Brown Paper Tickets website before he or she can successfully submit an act on the GBE website. 

The basic steps from the performer’s perspective are as follows:

1) Performer goes to the Act Submittal form on the GBE website.
1a) or Vendor goes to Vendor Bid

2) At the beginning (top) of the form, the performer/vendor is informed that he or she won’t be able to submit unless the fee is paid. Submitter (ie, performer/vendor) is notified it may take up to 5 minutes for the fee to be applied to his or her account. A link is provided that refers to the “ticket” performer needs to purchase.

3) submitter purchases the “ticket” for the fee.  A link was provided on the form, so the submitter got to the right fee for the type of bid.

4) Submitter returns to the GBE website and submits an act/vendor bid.

5) If the fee is paid, and enough time has passed for the GBE system to be updated, the submission is allowed. 

6) If the fee is not paid, the bid is saved as a draft. Submitter receives the same message as in step 1, including a link to the BPT website to purchase the “ticket”.

## Server Side

From the perspective of the GBE technical system, the process works as follows:

1) The six-digit event ID for the act/vendor submittal event is saved in the Brown Paper Events table, and is indicated with a flag named **“Act Submittal”**. (If more than one event is found, the first in the list is used).
NOTE:  need to extend to different types of submittal, but we can assume 1 and only 1 event if that helps (Betty)

2) When the performer is referred to the Brown Paper Tickets website, the referring URL is in the following format:

http://www.brownpapertickets.com/event/ID-XXX/YYYY

where XXX is the performer’s user id (integer), and YYYYYY is the six-digit BPT event ID for the act submittal fee. Thus the User ID of the logged in user is encoded in the URL that was created to refer the user to BPT.

3) Once every minute (via a Cron Job), the GBE website pulls the list of all tickets currently purchased for the expo, including the tickets for the application fee. This is done using the Order List API call defined here:

http://www.brownpapertickets.com/apidocs/2.0/orderlist.html

IMPORTANT NOTE: The API call was customized for the Great Burlesque Expo. The customized version of the API call includes the additional input argument 

includetracer=1

This causes the API call to return an additional output parameter in the XML output. That output is named tracker_id. This tracker_id includes the ID-XXX string used to encode the User ID as described in step 2. 

4) When the order list is read into the system, the system creates a “purchaser” and one or more “transactions” for each new transaction found. New transactions have ticket_number values (from the above API call) not found in the transaction table in the system. 

5) The system then attempts to match each new purchaser to a User in the User’s table. This is done as follows:

a. If the purchaser also has a “tracker_id” that (from the Order List API call) matches to the User ID of a user in the system, the purchaser is linked to the user id encoded in the tracker_id.

b. If this fails, then the system attempts to associate the purchaser to a user with a matching email address (gbe.Profile.purchase_email). 

(Added by Marcus DeBoyz)
c. If this fails too, then the system will attempt to associated the purchaser with a marching email address using the email address provided by the user at the time of sign up (user.email).  

d. If this also fails, the system will associate the purchaser with a limbo user. 

6) The system then saves the new purchaser and transaction objects to the database.

NOTE: When the once a minute cron job is run, the GBE system also goes through each purchaser assigned to the limbo user, and attempts to match the user with anyone with a matching email. Thus if the user creates an account after making the purchase, there is a good chance we can tie the user to his or her purchases. Purchasers, however, are never reassigned automatically once they are set.

7) When a user then attempts to submit an act/vendor bid, the system performs a query to see if the user is associated with one or more purchasers that have paid an act/vendor bid submittal fee.
NOTE:  We need to count discretely - the bid type (event type) has to be counted separately or an act bidder can pay for an vendor bid and then submit.

8) The system counts the number of act/vendor submittal fees paid. The system also counts the number of acts/vendorbids already successfully submitted.

9) The number of fees paid is greater than the number of acts/vendor bids submitted, then the user is allowed to finish the submittal process.