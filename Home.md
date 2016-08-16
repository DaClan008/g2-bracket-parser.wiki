## Welcome to our wiki

### goals
---------
* create a fast and efficient way to parse through a string to get data relating to brackets
* user should be able to easily customize bracket options and define what an opening and closing bracket is.
* Must be capable of adding a prefix to opening brackets and indicate whether the prefixed brackets has been used or not
* Should be able to "hide" certain brackets that is within "other" brackets (e.g. within single or double quotes).
* Speed is essential and a character should be iterated over only once.

### Future goals
----------------
* User should be able to parse normally or by using an extended method.
* The extended method should run after the normal parse, and run through each element in the result redefining the search.
* There could potentially be a regex expression that will remove certain children from the children list if it matches the expression.  or a negative expression where the item will be removed if the content does not match the child.
*  It should also be indicated if the expression should run on the text before the bracket (i.e. to determine applicability) and or whether expression should only run on the content inside the bracket.
*  The only thing that will happen is the child should be removed from the list.  The src, and content properties, length etc. will therefore remain unchanged.  This will have a similar effect that those previously caught brackets will be seen in the same light as if they were included inside single or double quotes during a standard run. 

### Summary
-----------
This was intended to be a quick solution and I have spent a day longer than I intended to on this.  For the moment this project is on hold, but will look to add the future goals when I have time.

Feel free to contact me about anything or make some pull request.

Thank you