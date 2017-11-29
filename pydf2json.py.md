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
![image_1](https://github.com/xamiel/images/blob/master/indirect_object_list.png)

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

# obj_val now contains everything you ever wanted to know about object 97. Even if it appears more than once. :)
```

The __map_object() function noted above is used exclusively internally by the pydf2json module but you could easily write your own to process the existing object map.

### Error Control:
I added an exception class call SpecViolation(). This will trigger when specification violations are detected and will cause pydf2json.py to immediately kick out this exception to the calling program. Example spec violation:
```bash
pydf.py testing123\0e3969c6906ac582dd27da9eec9ca8cab4c0caeb9257a6c489a2f0190323f128

SpecViolation(deobfuscate() failed. (trailer: offset: 2439346))
```
In this case, the above file had obfuscated named objects and when the attempt was made to deobfuscate, an error occurred. In this case, the function name was reported and the offset within the file was returned. Heres that section of the PDF:
```bash
0000041392 00000 n
0000041425 00000 n
trailer
<</Siz# 16/Root 1 0 R>>
startxref
41848
%%EOF
```
The file pointer was positioned at offset 2439346 when the error occurred, which is right in front of the word startxref. However the error was caused by deobfuscating the named objects in the dictionary that immediately precede it. Observe... 

/Siz#

That is a specification violation. It must be /Size. The attacker probably meant to write /Siz#65. The #65 would have been converted to 'e' but alas... the attacker either typoed, or did this on purpose in a vain attempt to evade analysis. Here's another one:
```bash
pydf.py testing123\9bcf05353f67d40387428c4e02ebce92707d0157c2e6aa39b68a1a7aaf5aca13

SpecViolation(Required 'Catalog' entry missing. ())
```
This happened after the pdf structure was completed and pydf2json attempted to get the summary information. While tracing the /Root entry to its Catalog, the Catalog object was found to not contain the entry `/Type /Catalog`. That is a violation. The entry is required. Here's that section of PDF:
```
trailer

<</ID
  [<A727613D0A2990F28408A41DF0924160> <A727613D0A2990F28408A41DF0924160>]
  /Info 1 0 R /Root 2 0 R /Size 412>>

# The root object is located in object 2 0. Here it is:

2 0 obj
<</0 499 /1 500 /189 0 /2 595 /3 0 /36 3 0 R /5 /period /57 /n /61 -250
  /8 /Page /89 0 /AcroForm /FontDescriptor /CharSet
  <</ColorSpace <</CS0 4 0 R>> /ExtGState <</GS0 5 0 R>> /Font
  <</T1_0 6 0 R /T1_1 7 0 R /T1_2 8 0 R /T1_3 9 0 R /T1_4 10 0 R /T1_5
  11 0 R /T1_6 12 0 R /T1_7 13 0 R>>
  /ProcSet [/PDF /Text]>>
  /Dests 0 /Filter /FlateDecode /FontFamily (The Serif Extra Bold)
  /FontFile2 14 0 R /Length 30646 /Names 15 0 R /Pages 16 0 R /Type
  /Font /ViewerPreferences 17 0 R>>
endobj

# The /Type has been set to /Font. Per the specification this entry MUST be /Catalog. Shenanigans!
```
Legitimate PDF creation applications should not violate these things. So a violation indicates tampering. No further processing is needed. Don't deliver the doc to the end user please. Thanks :)