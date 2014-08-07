The ticket status module allows you to add your own, custom status to each and every ticket.  This could range from "Open", "Shipped", "Preparing", "Bill", etc.  If you want it, you can add it.

# Ticket Queue
Now, just having a ticket status is not very helpful unless you can easily see them.  In the ticket view, with the Ticket Status Module enabled, it will display a column for the ticket status.  This field uses a shape you define (in the Admin Panel) and the name and colors of the status (again, in the Admin Panel).

![Ticket Queue View](http://s12.postimg.org/6hwf9mjl9/ticket_queue.jpg)

# Initial Setup
To install the module, you need to first download the zip of the most recent version.  Then, you want to upload the files to the server (those inside the upload folder).  After they are copied over, you need to log into the SCP side of your site. 

The first time you log into your site after copying the new files over you will notice that no tickets are showing up in the queue, and you are receiving SQL DB errors in your System Logs.  This is because the osTicket is trying to pull the status name for the ticket, but it is not setup yet.

To fix this, we need to initialize the Ticket Status mod.  Go to the Admin Panel (you must be logged in as a system administrator), go to the Settings tab, and click on Modules.  Here, you are going to want to check the box to Initialize Now.  After checking the box, click save changes.  This will install the initials tables needed for the mod.  After it is done, you should get a green message saying "Module Settings Updated Successfully".

After initializing, you should no longer get DB errors in your system logs and your tickets should return to the queue.

If you enable the module, you will be able to assign statuses to your tickets.  However, you currently do not have any statuses initially.  To start, we can add a new status.

To add a status, click on the modules tab.  Once there, go to the Status List on the sub menu.  Once on the Manage Statuses page, click on Add New Status.  Statuses have four fields they require filled - the status name (which is what you will see in the ticket and the queue), the foreground color (font color), background color (of the shape) and the border color (of the shape).  Each status can have a different set of colors to help distinguish them easier in the ticket queue.  Until a default shape is defined in the Settings -> Module page, you will not get a preview of how the ticket will look on this page.

To set up a shape, go to Status Objects on the Modules sub menu.  Click on Add New Object.  Here, you are only asked for a name.  Once you create the shape, you will be taken back to the list.  If you click on edit (next to your new shape), you are able to add any CSS property you wish.  Keep in mind, the properties are being assigned to a DIV.

Once your shape is complete, you can go back to the Settings -> Modules page and save your default shape and status.  The default shape is the one that is being displayed in the ticket queue and the default status is assigned to all new tickets that come in from any source other than staff.
