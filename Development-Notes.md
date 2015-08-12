- What Options should be available as options in document class specification
  * Cover style: either narrow or wide format
  * Columns: single or 2-column
  * Draft or final?  What would be the difference?  should draft only show box placeholder for images?
  * twoside printing:
  * default font size: 10pt, 11pt, 12pt.  with 11pt being the standard
  * letterpaper: mainly for access to page width and height macros.

- What custom functions or environments are necessary
  * \makecover requires rewrite for both the narrow and wide cover styles
  * \title - Report title
  * \subtitle - Report subtitle [optional]
  * \division - What division or program is producing the report.
  * \officeaddress - Office location information
  * \rearcover - create a standard USFWS rear cover [optional]

- Define spacing and rubber lengths for all sectioning commands
- Define lengths for \abovedisplayskip, \abovedisplayshortskip, \belowdisplayskip, \belowdisplayshortskip in the event equations are used in the report.
  * Should we allow for numbered equations, and if so should they be by section, or continuous across the entire document. Review  GJI class file
- Deal with USFWS fonts.  Consider trying to wrap into a package
- Set font sizes for various portions of the document like footnotes,small, and scriptsize
- For equations should we be using the Euler upright math font found which is part of AMSmath package?
- Create settings for page layout geometry including spacing for footnotes, and floats
- paragraph spacing
- Numbering of parts and sections 
- Decide on numbering and formatting of figures and tables
- Create function for applying credits to photos.
- list and itemize formatting
- Table of Contents and List of Tables and Figures formatting
- Page numbering
  * Where should it be located
- Literature cited
- frontmatter, backmatter, and appendices
- Fancy headers?
- function to create suggested citation?
- DOI number formatting and placement
- URL formatting