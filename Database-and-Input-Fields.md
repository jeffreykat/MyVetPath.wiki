The decisions regarding the input fields on the "Create Submissions" screen is based on the contents of the SQLite tables. Essentially, each attribute in the table will be captured by some input in this screen.

These attributes in the submission table will need some form of input field:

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