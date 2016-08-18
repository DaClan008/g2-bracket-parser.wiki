--------
## The concept
![](https://github.com/DaClan008/g2-bracket-parser/blob/DaClan008-Visuals/Untitled%20drawing.png)

The **`returned result`** from running parse function is an array of "`ResultSets`".  Please note that the "End" in red is completely ignored by the returned result array as it has no matching brackets that in that section.  Thus the returned array only contain `ResultSet` objects.

Each `resultSet` has one `match` item.  This is the top most bracket pair for that given `resultset`.

The **`match`** item may have either a string as its content, or an array of children with an endString.

The idea behind the **`Child`** object is to give detail of any `startString` and `content`.  But a child may also contain an arry of children itself, and also contain an 'endString'.

If you parse through any children array from 0 to length - 1 and print out the src property you will be able to build the string from scratch again.

The **`content`** property contains the entire string inside the bracket (excluding the bracket itself).  More detail about the bracket could be found in the bracket property of each child / match.

The child's **`src`** property is made up of startString + content of all children + endString and brackets.

The **'startString`** is either an empty string or contains all data before the bracket (the resultset does not have a startString though, only child elements will have).

The **`endString`** contains the string after the final child (i.e. if no further opening brackets is found, but there are still some characters left after the previous child has closed it's brackets.  (the resultset does not have an endString, and as said before the end at this level will be discarded).

## Example
----------
The result object will typically have the following structure for following string:
"The first part of string {within brackets {child1} some more data {child2} close bracket} the second part {last brackets} the end

```json
[
    {
        "src": "The first part of string {within brackets {child1} some more data {child2} close bracket}",
        "content": "{within brackets {child1} some more data {child2} close bracket}",
        "match": {
                     "src": "{within brackets {child1} some more data {child2} close bracket}",
                     "content": "within brackets {child1} some more data {child2} close bracket",
                     "startString": "",
                     "endString": " close bracket",
                     "children": [
                                     {
                                         "src": "within bracket {child1}",
                                         "content": "child1",
                                         "startString": "within brackets"
                                     },
                                     {
                                         "src": "some more data {child2}",
                                         "content": "child2",
                                         "startString": "some more data"
                                     }
                                 ],

                 }
    },
    {
        "src": " the second part {last brackets}",
        "content": "{last brackets}",
        "match": {
                     "src": "{last brackets}",
                     "content": "last brackets",
                     "startString": ""
                 },
    }
]
```

As could be seen the idea is that for each complete closing bracket group a new result set is generated.  A result set in this case is the 2 objects in the first array above.

The result set does not lose any information that goes before the first bracket, but lose all information that goes after the last closing bracket.  A new result set is created as soon as a previous result set has completely matched all it's opening brackets.  However the final result set will be lost if no opening bracket is fine and the end of the supplied string has been reached.

Inside a result set there are a few properties.  The first opening bracket information is found under match.  Each result set can only have one match object.  Each match object can however have anything from 0 to an infinite number of children.

Seeing that the match object itself and the children are the same type of object, the children could also have multiple children.  They will also have access and record the same type of data.  Have a look at the Children properties page for more information on the properties that are available for these objects.

## Index Value Details
----------------

````
    some string { this is #{ inside another } bracket }
    0123456789..||........|||..............|||........|
    ^           ^^        ^^^              ^^^       ^^
    '-- start---'|        |||              |||       |'-end
   contentStart--'        |||              |||       '--contentEnd
             prefixStart--'||              ||'-- endStart
            bracketStart---'|              |'--- end
              contentStart--'              '---contentEnd
````
Therefore:
ResultSet:<br />
   * start = 0
   * end = 50

match: <br />
   * start = 12
   * contentStart = 13
   * endStart = 41
   * contentEnd = 49
   * end = 50

match-children[0]:<br />
   * start = 13
   * prefixStart = 21
   * bracketStart = 22
   * contentStart = 23
   * contentEnd = 38
   * end = 39


