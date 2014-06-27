## URL Formats

For biddable items, use:

_class_/_action_/_id_

* Class = the class or something similar for the Biddable item in the model.py
* Action = what is happening in the form - common actions include create, edit, propose, review
* Id = optional, identifies the ID that is being worked with.  By default, assume that regular users should only be working with Ids of bids that they own and throw errors otherwise.  But actions like "create" don't need ids, as the id does not exist yet.

## View to Form to Model Mapping

<table>
<tr>
<td>test</td>
</tr>
</table>
