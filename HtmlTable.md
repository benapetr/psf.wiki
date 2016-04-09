HtmlTable can be used in order to create html tables, it's inherited from [[HtmlElement]]

Variables
===========

**Headers**: array of strings that are used as headers of table, by default empty, if empty there are no headers

**BorderSize**: Size of a border, by default 1

**Width**: Defines a width of table, by default NULL (if you don't set it, there will be no default for a table)

Functions
===========

**AppendRow(array $cells, $default_style = NULL)**: Insert a row to end of table
Parameters:
* **$cells**: strings that are used to fill in the cells in row (example: ```[ "cell 1", "cell 2" ]```)
* **$default_style**: can be an instance of HtmlTable_Cell that is forked for every new cell

**ToHtml()**: Returns a html code for table