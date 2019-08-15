Imagine that we need to create an application for a children’s department of a fictitious clinic in Montreal and we need to pull upcoming appointments booked by two different clinics in their network. The clinics use different APIs. One uses XML with Basic authentication and the other one uses JSON with JWT token authentication.

You need to make a unified system which will pull appointments from both sources (including doctor, specialty and patient information) and store them in the database. Try to make the system extensible so it can easily accept new API formats without adding another command to pull appointments from it. The system should import appointments once per day and it should import only appointments booked for patients who are under the age of 18. It should import appointments for one month in advance.

Front end should display only one page where we can select a doctor and a date and it should display appointments of the chosen doctor on the chosen date, along with the appointment start time and specialty name. Also, each appointment should display its state (upcoming or passed). Authentication is not required to see appointments.

Note that JWT token expires one hour after it is generated and we need to reauthenticate automatically whenever it expires.

Complete this mini project in 48 hours using Laravel framework. Using composer packages is not only allowed but highly recommended.
