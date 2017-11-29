# The pydf2json.py Module
It's main function is to break a PDF down into a json-style dictionary so that all its little individual parts can be accessed for analysis at will.

### Usage:
```python
import pydf2json

pdf_object = pydf2json.PyDF2JSON()
x = open(somefile.pdf, 'rb').read()

jsonpdf_tuple = pdf_object.GetPDF(x)
```
GetPDF() returns a 3 tuple list of data:
* [0] = The json-style dictionary of the entire PDF
* [1] = An object map allowing you to quickly locate within [0] the exact object name you're looking for
* [2] = A summary of important things that can be used to output pretty analysis results of the PDF

See the pydf.py code for an example of accessing the summary data.

### The Object Map
The object map was an important evolution of the code. Consider this excerpt from the json struct:
![](https://drive.google.com/file/d/1IScNJJQ1X4iSDojouoDfbktIUTXNElzG/view)

There's 411 indirect objects. If I'm looking at object 304 and I see that the rectangle for the URL im looking at is stored in object 97, how do I know which index holds object 97? Object numbers don't always appear in a PDF in numerical order. :) I would need to loop through every index and check to see if object 97 was there. For an inline analysis tool, that is highly inefficient. A better idea is go look at the object map and ask it which index holds object 97:
```python
def __map_object(self, pdf, omap, ref = None, offset = None, trace = False):
    # object map function definition:
     # pdf = the currently assembled pdf json struct
     # omap = the object map that was assembled with the __assemble_map() function
     # ref = the indirect reference we want to find
     # offset = not used. it's going away
     # trace = Set it to True to have function return actual value of ref instead of just its location.
     #         This is probably going to removed also since I might make it the default behavior.

    # Check out this function inside pydf2json.py to see how I accessed the object map for all the things
    return

obj_ref = '97 0' # Lets say we have our indirect reference stored in this variable. Lets go find it...

obj_val = self.__map_object(pdf['Body'], omap, obj_ref, None, True) 
# The 'offset' parameter in that function is going to be removed. I wound up not needing it.
# The 'trace' parameter causes it to return actual values instead of just the index of where something is located.
# I may make the trace=True the default action and then that can go away too.
# obj_val now contains everything you ever wanted to know about object 97. Even if it appears more than once. :)
```

The __map_object() function noted above is used exclusively internally by the pydf2json module but you could easily write your own to process the existing object map.