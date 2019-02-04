The decisions regarding the input fields on the "Create Submissions" screen is based on the contents of the SQLite tables. Essentially, each attribute in the table will be captured by some input in this screen.

These attributes in the submission table will need some form of input field:
* Client ID -  A foreign key from the Client table to determining which client has created the report. (EditText... or should we capture this automatically if the user is logged in?)

* Group Name - A foreign key from the Group table which holds what group this submission is apart of.
Defaulted to blank (EditText).

* Title - A varchar(255) value containing the title a Client Created. The title has to be unique for the client
only (EditText)
 
* Comment -  A varchar(255) value containing the comments a Client inputed when they where creating the
submission (EditText)

These attributes in the submissions table won't need input fields
* Internal ID - Created automatically using SQLite database

* Case ID - an integer number created by using the last two digits of the year and then a six digit running
total (how are we calculating this?). It’s primary use is to allow a pathologist to easily recognizing what submission they are working on. May be dropped in the future when the Use of this app expands.

* Master ID -  An integer which is filled when the submission is sent to the MySQL database. This will become
the primary key in the MySQL But will be a searchable value in the SQLite database.

* Date of Creation - A datetime value representing the date the submission was first created. Formated as
”YYYY/MM/DD HH:MM” (can be captured using built-in Android method)

* Submitted - A datetime value representing when the submission was sent to the MySQL database. Formated
as ”YYYY/MM/DD HH:MM”

* Report Complete - Report Complete: A datetime value for when the submission has been closed and the reports for the
submission have been finished. Formated as ”YYYY/MM/DD HH:MM”.

* Status Flag - Wasn't in data dictionary, but probably status of whether or not the submission was sent to the server.

These attributes in the Sample table will need some sort of input fields:
* Location of Sample - A varchar(255) value which contains the information of where the sample was taken from. For example Right leg, or blood from mouth. (EditText)

* Number of Sample - An integer representing the amount of a sample taken. (EditText that only takes numbers as input)

* Sample Collection Date - A date value representing when the sample was collected. Formatted as ”YYYY/MM/DD”. (DatePickerDialog)

* Name of the sample - A varchar(30) representing the name of the sample (EditText)

These attributes in the Sample table won't need some sort of input fields:
* Sample ID - A primary key in the form of an integer value. Generated with a running total on the SQLite
Database.

* Internal ID - A foreign key from the Submission table. Also a primary key in combination with Sample ID.

These attributes in the Sick Element table will need some sort of input fields:
* Sick Element Name - A varchar(30) value contain a Client created name for the animal. (EditText)

* Species - A varchar(30) value containing what species the animal is. (EditText)

* Sex - A varchar(1) value containing the sex of the animal. M for male, and F, for female (Spinner?)

* Euthanized - A binary value representing if the animal is euthanized or not.

* Date of Birth - A date value representing the birthday of the animal. Formated as ”YYYY/MM/DD”. (DatePickerDialog)

* Date of Death - A date value representing the date of death for the animal. Formated as ”YYYY/MM/DD” (DatePickerDialog)

These attributes in the Sick Element table won't need some sort of input fields:
* Sick Element ID - A primary key, an integer value which is generated with a running total on the SQLite
database.
 
* Internal ID - A foreign key from the submission table. A primary key in combination with the Sick Element
ID.
