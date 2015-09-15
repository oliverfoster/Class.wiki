| Function | Description |
| -------- | ----------- |
| trim(string) | Trims a string |
| keys(object) | Returns an array of object keys |
| values(object) | Returns an array of object values |
| each(object, callback) | Iterates through object keys or array items |
| some(object, callback, context) | See UnderscoreJS |
| map(object, callback, context) | See UnderscoreJS |
| result(object, property, fallback) | See UnderscoreJS |
| clone(into, [using]) | Deep clone an object or one object into another |
| merge(into, using) | Deep merge two objects (strings, numbers and arrays are all overwritted) |
| concat(into, using) | Deep concat two objects (strings, numbers and arrays are all concatinated) |
| extend(into, using) | Shallow merge two objects |
| pluck(array, objectPropertyName) | Returns an array of values from an array of objects |
| equal(variable1, variable2) | If either is a falsey, checks if they are the same type and value. If the variables have different types and are both a string, number or boolean, does a value compare. If the variables are both an array, checks to see if they are the same instance. If both values are an object, checks to see if the key values from variable two are the same are the key values from variable 1 | 
| indexOf(array, name, uidsArray) | Similar to pluck, returns the index of the first object in the array with a propery of ``name`` occurring in the ``uidsArray`` |
| indexOf(array, object) | Returns the index of the first object in the array which is ``equal`` to the object specified |
