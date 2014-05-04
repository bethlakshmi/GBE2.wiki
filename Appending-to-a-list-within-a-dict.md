Scenario: you have a dictionary mapping some keys to lists of values. You want to safely append value **val** to the list at **key**. The problem: you can't be sure that **key** exists in the dict, so 

    some_dict['key'].append(val)

may fail. 

The most idiomatic construction for this uses the get() method, supplying an empty list as the default value:

    somedict['key'] = some_dict.get('key', []).append(val)

This is not as legible as we'd like, but it is safe to use. 