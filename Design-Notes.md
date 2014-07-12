## URL Formats

For biddable items, use:

_class_/_action_/_id_

* Class = the class or something similar for the Biddable item in the model.py
* Action = what is happening in the form - common actions include create, edit, propose, review
* Id = optional, identifies the ID that is being worked with.  By default, assume that regular users should only be working with Ids of bids that they own and throw errors otherwise.  But actions like "create" don't need ids, as the id does not exist yet.

## View to Form to Model Mapping

<table>
<tr>
<th>Front end access</th>
<th>View Function</th>
<th>Form Class</th>
<th>Model Class</th>
</tr>
<tr>
<td>/ or index.html or Home</td>
<td>View Function</td>
<td>Form Class</td>
<td>Model Class</td>
</tr>
<tr>
<td>Logout -> Update Profile</td>
<td>update_profile</td>
<td>ParticipantForm, ProfilePreferencesForm</td>
<td>Profile, ProfilePreferences</td>
</tr>
<tr>
<td>?? profiles ??</td>
<td>profiles</td>
<td>Form Class</td>
<td>Model Class</td>
</tr>
<tr>
<td>??admin profile??</td>
<td>admin_profile</td>
<td>Form Class</td>
<td>Model Class</td>
</tr>
<tr>
<td>I Want To... -> Bid an Act</td>
<td>register_persona, bid_act</td>
<td>Form Class</td>
<td>Model Class</td>
</tr>
<tr>
<td>Personal Sidebar, link to acts not submitted</td>
<td>edit_act</td>
<td>Form Class</td>
<td>Model Class</td>
</tr>
<tr>
<td>Review Acts</td>
<td>review_act_list</td>
<td>Form Class</td>
<td>Model Class</td>
</tr>
<tr>
<td>Click item within review act list</td>
<td>review_act</td>
<td>Form Class</td>
<td>Model Class</td>
</tr>
<tr>
<td>I Want To... -> Bid a Class</td>
<td>bid_class</td>
<td>Form Class</td>
<td>Model Class</td>
</tr>
<tr>
<td>Personal Sidebar, link to classes not submitted</td>
<td>edit_class</td>
<td>Form Class</td>
<td>Model Class</td>
</tr>
<tr>
<td>Review Class</td>
<td>_review_class_list_(TBD)</td>
<td>Form Class</td>
<td>Model Class</td>
</tr>
<tr>
<td>Click item within review class list</td>
<td>_review_class_(TBD)</td>
<td>Form Class</td>
<td>Model Class</td>
</tr>
<td>I Want To ... -> Propose a Class or Panel</td>
<td>propose_class</td>
<td>Form Class</td>
<td>Model Class</td>
</tr>  
<tr>                  
<td>I Want To... -> Volunteer</td>
<td>create_volunteer</td>
<td>Form Class</td>
<td>Model Class</td>
</tr>
<tr>
<td>Review Volunteers</td>
<td>review_volunteer_list</td>
<td>Form Class</td>
<td>Model Class</td>
</tr>
<tr>
<td>Click item within review volunteer list</td>
<td>review_volunteer</td>
<td>BidEvaluationForm, and readonly - VolunteerBidForm</td>
<td>displays - Volunteer, uses - BidEvaluation</td>
</tr>
<tr>                  
<td>I Want To... -> Sell My Stuff</td>
<td>create_vendor</td>
<td>Form Class</td>
<td>Model Class</td>
</tr>
<tr>
<td>Review Vendors</td>
<td>_review_vendor_list_(TBD)</td>
<td>Form Class</td>
<td>Model Class</td>
</tr>
<tr>
<td>Click item within review volunteer list</td>
<td>_review_vendor_(TBD)</td>
<td>Form Class</td>
<td>Model Class</td>
</tr>
<tr>
<td>Sidebar - edit persona</td>
<td>edit_persona</td>
<td>Form Class</td>
<td>Model Class</td>
</tr>       
<tr>
<td>???</td>
<td>create_troupe, create_combo</td>
<td>Form Class</td>
<td>Model Class</td>
</tr>     
<tr>
<td>Login</td>
<td>login</td>
<td>Form Class</td>
<td>Model Class</td>
</tr>     
<tr>
<td>Logout</td>
<td>logout</td>
<td>Form Class</td>
<td>Model Class</td>
</tr>     
<tr>
<td>Register (available when not logged in</td>
<td>register</td>
<td>UserCreateForm, ProfileForm</td>
<td>User, Profile</td>
</tr>     
<tr>
<td>Update Profile (when logged in), also somes from first Register</td>
<td>update_profile</td>
<td>ProfilePreferencesForm, ParticipantForm</td>
<td>Profile, ProfilePreferences</td>
</tr>     
</table>
