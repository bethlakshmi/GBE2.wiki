Scenario: you have a list of some sort, and you'd like to remove the duplicates from that list. Order is not significant, or you're okay with applying a sort to the result. 


Solution: In this case, you want to use the set() function to create a set from the original list, and then optionally use list() to cause the result to be a list:

    hasdups = some_list_with_dups()
    nodups = list(set(lst)) 

If you'd like a sorted list, use the sorted() function on the set. 

    hasdups = some_list_with_dups()
    sorted_nodups = sorted(set(lst)) 