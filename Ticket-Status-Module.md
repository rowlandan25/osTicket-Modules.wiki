The ticket status module allows you to add your own, custom status to each and every ticket.  This could range from "Open", "Shipped", "Preparing", "Bill", etc.  If you want it, you can add it.

# Ticket Queue
Now, just having a ticket status is not very helpful unless you can easily see them.  In the ticket view, with the Ticket Status Module enabled, it will display a column for the ticket status.  This field uses a shape you define (in the Admin Panel) and the name and colors of the status (again, in the Admin Panel).

![Ticket Queue View](http://s12.postimg.org/6hwf9mjl9/ticket_queue.jpg)

# Initial Setup
To install the module, you need to first download the zip of the most recent version.  Then, you want to upload the files to the server (those inside the upload folder).  After they are copied over, you need to log into the SCP side of your site. 

Once these files are copied onto the server, we need to initialize the module.  Go to the Admin Panel (you must be logged in as a system administrator), go to the Settings tab, and click on Modules.  Here, you are going to want to check the box to Initialize Now.  You will be prompted that you should always back up your files and database before installing any module.  If you have made a copy of your database, click on OK.  This will install the initial tables needed for the mod.  After it is done, you should get a green message saying "Module Settings Updated Successfully".

With v1.9.4 of osTicket, statuses are built into the core system.  To change the display colors of those statuses, go to the Admin Panel -> Manage -> Lists.  Click on the Ticket Statuses List that osTicket created.  When you go to the list and click on one of the status, you will see three boxes - Background Color, Foreground Color, and Border Color.  Fill in values for these three fields and hit save.

If you upgraded from a previous build of this module, you will also need to choose a state for the ticket (open or closed).  Choosing the state and the colors will need to be done on every status before it can be used in the future.
A long oval shape is included in every release including and after Build 1008.  To create a new object, go to Admin Panel -> Modules -> Statuses and click on Add New Shape.  Give the shape a name and save it.  Once saved, you are able to add any CSS property you wish to the shape.  Keep in mind, the properties are being assigned to a DIV.
