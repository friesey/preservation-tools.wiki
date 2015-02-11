Pdf Twin Tester Summary & Tutorial

This tool compares two PDF Files. It comes in three versions:

Version 1: The user is asked to choose 3 things:
* the folder, where the output-xml and xslt Sheet will be stored
* the Original PDF which is to compare with
* the migrated PDF

Version 2: The user is asked to choose one folder:
The program will put the output-xml and xslt Sheet in the chosen folder. Furthermore, it will compare each PDF file with each other which has the same title. If there is no title in the XMP metadata, or the PDF file does not find a "partner" with the same title, it will be ignored. All other non-PDF-files and somehow broken or encrypted PDF files are ignored, too.

Version 3: Is almost the same, but without calculating the Leveshtein Distance for the whole PDF, as this is very time-consuming and might not be handy while examining large folders.

The tool does the following under the hood:
All the lines of both PDF are extracted. Afterwards, the tool compares the lines one-by-one: 
Original PDF line 1 is compared to Migrated PDF line 1 and so forth.
If the lines are not alike, the Levenshtein distance is calculated to get a clue, if there is only a tiny difference or the whole line is messed up or maybe even shifted.

At the end - which is really time-consuming and causes the tool to need some time - the Levenshtein Distance for the whole PDF is calculated, meaning, how many lines are different. Sometimes, a line just get shifted at the beginning which causes all the following lines to be in the wrong order and different, but the PDF might not even look all that different.

The program adds all the difference in each line and then tests if the differences in the whole document are alike. If not, it is very likely, that a line got shifted.

You get an XML /HTML output (XML translated by an XSLT Sheet so you can look at 2 nicely formatted tables in a browser). 

It shows all the compared PDF files and if they are indeed Twins and if not, another table with all the differences is shown.

Here is an example of the tables:
![First Table Example](https://drive.google.com/?tab=wo&authuser=0#folders/0Bycq9U8hTkI6WUQ1Yk93SGhxWUU)

![Second Table](https://drive.google.com/?tab=wo&authuser=0#folders/0Bycq9U8hTkI6WUQ1Yk93SGhxWUU)

If you are trying to examine too many PDF files at once, which have the same title but really have many lines with many differences, the tool might need mighty long.

Otherwise, there are no known issues yet.
Let me know if you find some.


