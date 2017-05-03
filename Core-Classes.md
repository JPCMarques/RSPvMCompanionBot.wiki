These data objects have **all** their attributes public. 

They only contain data structures, not containing any methods besides constructor.

This is to ease (possible) future marshalling and unmarshalling to local server files to help in the caching process (low priority, as it will cache when in execution already).

The accessing classes are the ones responsible to ensure security of data. These classes only structure the data.