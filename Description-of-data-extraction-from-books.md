## 1. PDF to HTML with ABBYY Finereader
PDF documents were opened in ABBYY FineReader 12 Professional. The automatic scanning commenced. When finished, files were saved in HTML format. 

Options for ABBYY scanning were selected as follows: 

**Document menu**
Document languages = Scientific names; Finnish; Latin
Document type = auto
Color mode = full color

**Scan/Open menu**
General: 
Automatically process pages as they are added = Selected
Read page images (includes image preprocessing) = Selected

Image preprocessing options selected:
Split facing pages
Detect page orientation
Deskew images
Straighten text lines
Correct trapezoid distortions
Correct image resolution

**Read menu**
Reading mode = Thorough reading

Detect structural elements (all selected):
Headers and footer, Footnotes, Table of contents, Numbered lists

Training = Use only built-in patterns

**Save menu**
HTML:
Document layout = plain text
Text settings = keep headers and footers
Picture settings = compact size (150dpi), keep pictures selected
Encoding = Unicode (UTF-8)
Book settings: nothing selected

**Advanced menu**
Verification:
Stop at words with low-confidence characters = selected
Stop at non-dictionary words = selected
Ignore words with digits and special characters = selected


## 2. HTML to XML
The HTML files are opened by Kaira's HTML chunking module. The code for the logic outlined here can be found under the path `book_extractors/karelians/chunktextfile.py`. The package used for parsing the HTML and creating the XML document is [lxml](http://lxml.de/) version 3.8.0. The package used for the regular expressions used in chunking is [re](https://docs.python.org/3.5/library/re.html), default version distributed with Python 3.5.2. 

1. All `<sup>` and their corresponding `</sup>` tags are removed from the file.
2. Each remaining element in the HTML file is crawled through. If the element contains the attribute `src`, the code looks backwards and forwards, trying to find a caption with a name. It copies the image file specified by the path in `src` and makes the filename of the new, copied file, match the person name found in the caption.
3. Using a number of different criteria, the code tries to figure out what the element contains, in the following order. The first criterion that is fulfilled determines what the nature of the element's contents are considered to be:
    * If the contents of the element are an integer, it is considered a page number and used for tagging person entries with an approximate page number.
    * If the first 100 characters in the element's contents are upper case, and the element's contents contain a match for a regular expression designed to find names in the book's data, this is considered the beginning of a new person entry. If the code was in the process of creating a person entry, that person entry is now considered finished. 
    * If neither of the two criterion above are fulfilled and the code has previously found a person entry that we are still in the process of creating, we consider the contents of this element to be the body of text that makes up the person entry, or a part of it.
        * If the body of text contains a name as determined by the name detecting regular expression, it is assumed that a new person entry is starting from "within" another person's entry. The creation of the current person entry is finished, and the creation of a new person entry is started, with the name found in the body of text as the name of the new person entry.
        * If the above criterion is not satisfied, the text inside the element is added to the current person entry's entry.


## 3. Removing the duplicates

## 4. Data extraction from XML-files