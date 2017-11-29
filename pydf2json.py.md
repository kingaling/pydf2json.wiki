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

The object map was an important evolution of the code. Consider this... 
![Indirect Objects](https://drive.google.com/file/d/1IScNJJQ1X4iSDojouoDfbktIUTXNElzG/view?usp=sharing)