# Match / Child Propertis
=========================

The match property under the Result Set and the child property is derived from the same object.  Each of these objects represent potentially a fully closed bracket pair.  The match property of the result set is just the top most parent of these objects.

The following properties could be found in each of these objects:

| Property     | Information
| -----------: | ---------- 
| src      | The source string for the given result (including the brackets).
| content  | The content inside the brackets (excluding the brackets itself)
| start    | The starting index for the src string.  This means the first character including opening bracket and prefix.
| bracketStart | The index where the opening bracket will start.  (excluding prefix)
| contentStart | The index where the content will start excluding the brackets and prefix.
| end      | The index of the last character of the src string.  This includes the closing bracket's index.
| contentEnd   | The index of the last character of the content, before the closing bracket has been reached.
| lines    | The total amount of "\n" characters found in the src string.
| closed   | Whether the current bracket has been sufficiently closed with a closing bracket (i.e. { -> needs } to be true).
| length   | The length of the src string.
| count        | The total number of "children" or child bracket have been found in this item.
| children     | All the direct children objects.  A child is created whenever an opening bracket is found inside a child / match object.
| bracket      | Information of the bracket that caused the creation of this item.  i.e. what caused this item to be considered as opened or closed.
| isPrefixed   | Determine if this item used a prefix in front of an opening bracket (i.e. #{ ).
| prefixedChildren | Determine if any of the children used a prefix in front of an opening bracket.

Information currently showing that should be removed are:
* `prefixedBracket` -> which is the prefix together with the opening bracket that was responsible for creating this item.  This information is however contained in the "bracket" property.
* `parentBracket` -> contains details of parent brackets.  This is essential when ignoreMissMatch information is passed with information.  Therefore it is merely an internal usage property and should be removed from the result object.