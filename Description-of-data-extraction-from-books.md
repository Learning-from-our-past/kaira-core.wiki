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
The books may contain duplicate people (the "Siirtokarjalaisten tie" book series contains some individuals, who have four entries in the book series) with entries of varying lengths. The information in the different entries is mostly the same, but in most cases something is written in a different way, or there is an additional sentence in the additional entry. These duplicates need to be removed from the XML files and the best (as determined by some objective measure) text entry should be kept.

The code used for duplicate deletion can be found under the path `book_extractors/karelians/duplicate_deleter.py`. The deletion method uses the [regex](https://pypi.python.org/pypi/regex/) package, version 2017.1.17, the [ssdeep](https://pypi.python.org/pypi/ssdeep) package, version 3.3 and the [jellyfish](https://pypi.python.org/pypi/jellyfish) package, version 0.5.6.

The following logic is run on each entry in the XML file(s) provided to the duplicate deleter:

1. Compare the **current entry** against every **unique entry** we have encountered so far in the following order:
    1. Check if the current entry's **name** and **date of birth** match any entry in the **list of unique entries** so far.
    2. Check if the current entry's **text content** is more than **80 %** similar to any entry in the **list of unique entries** so far.
        * The similarity is compared with **ssdeep**, through its **fuzzy hashing** feature.
        * In case there is no match, we also store every entry that is more than **30 %** similar in a **list of potential matches**.
    3. Compare the current entry's **name** and **date of birth** against the **names** and **dates of birth** of each entry in the **list of potential matches** compiled in the last step.
        * Check whether the **dates of birth** match and that there is, at most, a difference of **four** characters in the **names**.
        * Check if there is, at most, a **one** character difference in the **names**.
2. The first condition in the first step to be satisfied causes the comparisons to cease and flags the **current entry** as a duplicate. If the current entry **is** a duplicate, jump to step number **three**. If the current entry **is not** a duplicate, jump to step number **five**.
3. Check whether the text content of the **current entry** or the matched previous **unique entry** is longer.
    ** If the text content of the **current entry** is longer, replace the matched previous **unique entry's** text content with the **current entry's** text content.
4. Delete the **current entry** from the XML file. Proceed to the next entry and jump back to step number **one**.
5. Add the **current entry** to the **list of unique entries** encountered so far. Proceed to the next entry and jump back to step nubmer **one**


## 4. Data extraction from XML-files