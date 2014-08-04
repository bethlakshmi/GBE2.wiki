GBE has a simple privilege management system, detailed here. 

1. Needed Functionality: 
  1. restrict certain administrative pages to assigned administrative users. 
  1. display special-privileges menu to privileged users (and not to non-privileged users)
  1. display just the menu items that user is authorized to access. (ie, only show Review Acts item to act reviewers 
1. Requirements and Restrictions: 
  1. Must allow permissions to be granted selectively - a user gets exactly the permissions we want to allow them, not "all permissions". (so is_admin() is out!)
  1. Should allow us to present content selectively - a volunteer reviewer gets to administer ticketing and scheduling etc. 
  1. Must be easily extended, to allow new permissions to be added w/o DB refresh. 
  1. Must be easy for non-technical users (if authorized) to assign permissions - if web devs are required to set someone up as a volunteer reviewer, this is not acceptable. 


Implementation notes:
The current implementation uses Django Groups as markers for permission levels. This means that users with staff permissions - any users with staff access - can easily assign or remove permissions from the admin layer. 
Groups are generally intended to gather up clusters of field modification and access privileges. We use none of this functionality. The only thing we use here is the fact that Groups exist and can be easily accessed through the User object. 


Ways this can fail:
1. If we roll over the DB, we will lose the existing groups (since they are stored in the DB). If this happens, groups must be re-added manually, or no users will have permissions on any GBE administrative screens. 
1. This implementation depends on string comparisons. Obviously, if we mistype a group name, the comparison will fail. 
