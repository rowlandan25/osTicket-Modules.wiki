# Build 1009
**osTicket Version** v1.9.4

**Module Version** [v1.1](https://github.com/rowlandan25/osTicket-Modules/releases/tag/v1.1-alpha.1009)

**Release Type** Alpha (Pre-Release)

**Release Date** November 18th, 2014

_Quick fix for bugs identified in Build 1008._

## Included Modules
* Status Colors & Shapes (v1.1.02)

## Modified Files
* Main Directory
  * include
    * staff
      * settings-modules.inc.php
      * modules.inc.php
      * modules-changelog.inc.php
      * modules-modstat.inc.php
      * tickets.inc.php

### Bug Fixes
* Fixed a database inaccuracy caused by misconfigured SQL Insert for status color fields.
* Github Issue #14 - Corrected an issue where the status color would not display in the ticket queue.
* GitHub Issue #15 - Corrected an issue where the status would show a previous status's colors if it does not have any colors defined.
* GitHub Issue #17 - In some locations, the Foreground Color variable was pulling the Background Color and vice versa. This has been fixed on the Settings -> Module page and the Modules -> Statuses page.
* GitHub Issue #18 - Changed the way the Status column shows in the queue. It is now next to the Priority column and does not replace the Priority column.

***

# Build 1008
**osTicket Version** v1.9.4

**Module Version** [v1.1](https://github.com/rowlandan25/osTicket-Modules/releases/tag/v1.1-alpha.1008)

**Release Type** Alpha (Pre-Release)

**Release Date** November 17th, 2014

_Upgraded to osTicket v1.9.4. This release starts the process to modify as few osTicket files as possible, moving those changes instead into new files more easily integrated into future osTicket releases._

## Included Modules
* Status Colors & Shapes (v1.1.01)

## Modified Files
* Main Directory
  * include
    * staff
      * modules.inc.php
      * modules-changelog.inc.php
      * modules-modstat.inc.php
      * modules-shape.inc.php
      * settings-modules.inc.php
      * tickets.inc.php
    * class.nav.php
  * scp
    * admin.inc.php
    * module.php
    * settings.php
    * tickets.php

### Bug Fixes
* GitHub Issue #5 - Corrected an issue where ticket would not appear to update
* GitHub Issue #8 - Corrected an issue where changing the sort would change the status a ticket showed

### Major Changes
* Upgraded the code base to osTicket v1.9.4
* Moved upgrade files & operations out of class.config.php into modules.inc.php
* Removed SQL Table Definitions out of bootstrap.php into modules.inc.php
* Integrated Status module with osTicket's built in Statuses part of v1.9.4
* Removed unused database items from previous versions
* Created logic to determine whether the module pack has ever been installed before in order to better facilitate installation or upgrading

### Orphaned Files
If you are upgrading from a prior build of this module pack, the following files can be deleted from your web directory as they are no longer used.

* includes
  * staff
    * modules-editobject.inc.php
    * modules-ediststatus.inc.php
    * modules-list.inc.php
    * modules-modlist.inc.php
    * modules-newobject.inc.php
    * modules-newstatus.inc.php
    * modules-objects.inc.php

***

# Build 1006

***

# Build 1005

***

# Build 1004