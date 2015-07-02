This is the summary of work that needs to be done and who needs to do it in light of the fact that our ticketing expert will be leaving after 8/22.

# By Friday - needed for integration

A function that Jon can call that gives a username and a ticket id (or event id - which ever is easier) - if the username is an odd number of characters, the function will answer "true! the user has purchased this!", if the username is an even number of characters the function will answer "false!! the user has NOT purchased a ticket for this!" - which lets Jon do the bid-side coding.

This is a TEMPORARY measure and will be replaced on 8/20.

This is Betty's idea because it isolates the integration point while giving both a positive and negative thread to test with.  The key elements on this point are that we can associate a user identity with a flexible choice of what they bought, because we intend to reuse the logic for vendor bid and act bid.

Marcus will send follow up when ready.  Earlier is better and if Jon can't take integration with the bid checking he already has, I can take it on Sunday afternoon.


# 8/22 Deadline
Marcus agreed to cover development work for 8/20 giving 2 days to test - that is documented [here](https://github.com/bethlakshmi/GBE2/wiki/Ticketing-for-bid-submission-blocking-%28the-8-22-work%29).  

Key elements:
* cron job
* data structure that is extensible for both acts & vendors (and future types)
* link to purchase_email that is already in gbe.Profile
* experience with problems from last year in particular:  two flows - user uses form & user finds BPT and buys before creating a user account, two email addresses - the one you want to hear from us with, and the one you linked to paypal, vagaries of BPT API.

Jon owns the bid side.  If it was in the expo/gbe folder prior to my vacation (or evolved from those designs as part of feedback from Scratch) then IMO it's Jon's and mine to debug.  If it was in ticketing and needed to mature it's Marcus' until 8/22 and then I'm willing to support it.

Schema updates will be required.  Marcus will coordinate.  

# Additional items for Marcus

These are things that I need from Marcus but not necessarily on 8/22
- documented workflow for how to add an Event Id uploaded to wiki (today)

# Post 8/22:

I'm glad for it to be whoever wants it after seeing the infrastructure on 8/22.  I'll take, or give it away:

1.  link ticketing to schedule items - given that we have no schedule items yet, this can't be done now.  In the old system, you went to a screen in ticketing (exists now), edited the ticket item and then picked what schedule items (aka "events" in the old system) were attached.  Then, if the ticket item was active, there was a link to the ticket and where to buy it (also not yet done).  It's not hard once scheduling is up.  
2.  reporting - we showed counts per ticket or event - how many tickets, at what price, were purchases.  Not done yet.  Pretty easy, the key is the data (to be done in 8/22 work) and Scratch's brain on what he wants to see and how.  We have the model of the old reports which Betty can stage and screen shot quickly, but "take screen shot and do XYZ" is a useful conversation to be had with Scratch.
3.  view tickets for user - another type of reporting - you used to be able to see the user's profile and see what she/he purchased.  The data will be there with the 8/22 work, but the display will not be.
4. user gets list of purchases - was on the users' home page - same as #3, but for user, not for admin and located on the home page.  Same thing - easy, once 8/22 work is done.

All together, these items are lower risk and not hard.  I understand well enough what's invovled that I'd feel comfortable doing the work, and I'm willing to say we can handle it.

1 requires scheduling data to be in a stable state

2 requires a baseline conversation with Scratch.  Can wait until November

3 & 4 become high importance after some critical mass of tickets are purchased.  A very strong place to start is #3 as an ASAP task to trade against ticketing.  #4 is so close we should do shortly after.






