-----------------------
The match property under the Result Set and the child property is derived from the same object.  Each of these objects represent potentially a fully closed bracket pair.  The match property of the result set is just the top most parent of these objects.

The following properties could be found in each of these objects:

| Property | Type    | Information 
| -------: | ------- | :-----------
| src      | string  | The source string is the entire string make up of the current child (i.e. from opening to closing bracket).
| content  | string  | Is only that part of the string that is inside opening and closing brackets.
| startString  | string  | A string value that is directly in front of the bracket.
| endString    | string  | A string value of the content that followed the last closing bracket of a child element.  This will mostly be an empty string, unless content follows the closing bracket.  Once again this is only applicable to child elements and not the resultSet.  Content that follows the last closing bracket in a resultSet will be ignored.
| start    | integer | The starting index for the src string.  This relate to the string provided to parse through.
| prefixStart | integer | The index where the prefix in front of the opening bracket starts
| bracketStart | integer | The index where the opening bracket will start (thus if the bracket.length = 1 this will be contentStart - 1)
| contentStart | integer | The index where the content will start excluding the brackets.
| contentEnd   | integer | This will also differ from normal end by the total length of the closing bracket (usually 1).
| endStart | integer | The index where the endString variable (if any) starts.
| end      | integer | The index of the last character of the src string.
| lines    | integer | The total amount of "\n" characters found in the src string.
| closed   | boolean | Whether the current bracket has been sufficiently closed with a closing bracket (i.e. { -> needs } to be true).
| match    | object  | The matching data or data that is inside the brackets.
| length   | integer | The length of the src string.
| count        | integer | The total number of "children" or child bracket have been found in this item.
| children     | child[] | All the direct children objects (with same properties as this).  A child could be a closed bracket pair that is found inside the current item.
| bracket      | object  | Information of the bracket that caused the creation of this item.  i.e. what caused this item to be considered as opened or closed.
| isPrefixed   | boolean | Determine if this item used a prefix in front of an opening bracket (i.e. #{ ).
| prefixedChildren | boolean | Determine if any of the children used a prefix in front of an opening bracket.

Information currently showing that should be removed are:
* `prefixedBracket` -> which is the prefix together with the opening bracket that was responsible for creating this item.  This information is however contained in the "bracket" property.