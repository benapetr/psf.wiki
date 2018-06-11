Welcome to the psf wiki!

Doxygen class docs: http://petr.insw.cz/psf/docs/html/annotated.html

**IMPORTANT:** PSF contains huge amount of classes and I don't have time to write a lengthy documentation for all of them. This wiki contains just a small subset now. You are welcome to extend it. For a list of all classes, use doxygen, or browse the code.

# Class reference list:

## Html pages primitives
* [[HtmlPage]]: Html page
* [[HtmlTable]]: Html table
* [[HtmlTable_Cell]]: Html table cell

## Utilities
* [[GitHub_Ribbon]]: Creates a simple ribbon in corner of page linking to github repository

# Functions
* **psf_string_startsWith($string, $text)**: returns true if $string starts with $text
* **psf_version()**: returns version of psf framework
* **psf_curl($link, $timeout = 5)**: requires curl php module - will download a content of web page and return it as a string