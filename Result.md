# Result
========

The result object will typically have the following structure for following string:
"The first part of string {within brackets {child1} some more data {child2} } the second part {last brackets}

```json
[
    {
        "src": "The first part of string {within brackets {child1} some more data {child2} }",
        "content": "{within brackets {child1} some more data {child2} }",
        "match": {
                     "src": "{within brackets {child1} some more data {child2} }",
                     "content": "within brackets {child1} some more data {child2} ",
                     "children": [
                                     {
                                         "src": "{child1}",
                                         "content": "child1",
                                     },
                                     {
                                         "src": "{child2}",
                                         "content": "child2",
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
                 },
    }
]
```