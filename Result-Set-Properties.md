# Result Set Properties
=======================
A result set is the object that will show in the result list only when there is a opening bracket found.  If no bracket has been found and the last character has been iterated over, the Result set will not be returned as a result of the parse function.  

Main Properties
---------------
A result set has the following main properties:

| Property | Information 
| -------: | :-----------
| src      | The source string for the given result.
| content  | The content inside the brackets.
| start    | The starting index for the src string.  This relate to the string provided to parse through.
| end      | The index of the last character of the src string.
| lines    | The total amount of "\n" characters found in the src string.
| closed   | Whether the current bracket has been sufficiently closed with a closing bracket (i.e. { -> needs } to be true).
| match    | The matching data or data that is inside the brackets.
| length   | The length of the src string.

Further Properties
------------------
Other properties could also be found on the object.  These are:
| Property | Information 
| -------: | :-----------
| prefixedChildren | A boolean indicating whether or not any of the children has make use of a prefix in front of a bracket, or to determine an opening bracket exist.

Seeing that this object itself is not a "bracketed" information object, it cannot be prefixed itself.