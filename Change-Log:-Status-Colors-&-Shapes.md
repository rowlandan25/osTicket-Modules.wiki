# Build 1009
**osTicket Version** v1.9.4

**Module Version** v1.1

**Release Type** Alpha (Pre-Release)

**Release Date** November 18th, 2014

_Quick fix for bugs identified in Build 1008._

### Included Modules
* Status Colors & Shapes

### Modified Files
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

***

# Build 1006

***

# Build 1005

***

# Build 1004