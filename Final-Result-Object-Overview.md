![](https://drive.google.com/file/d/0B27oiKQLbhhpM0dackNxZzFDdG8/view?usp=sharing)--------
## The concept
![start { inside { child 1 } end 1 } end](https://drive.google.com/file/d/0B27oiKQLbhhpM0dackNxZzFDdG8/view?usp=sharing)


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