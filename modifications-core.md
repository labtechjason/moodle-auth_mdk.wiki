## Moodle Modifications

Listed below is an index  of the modifications that currently exist in both Moodle and the LabTech University in general.

---

#### UN-13 Set git ignores for all versioned dependencies
Jira Reference: [UN-13 Set git ignores for all versioned dependencies](https://jira.labtechsoftware.com/browse/UN-13)  
SHA: a5c3785ed8d6a35868bc169f07e40e889087fd2e

__Files Modified:__
* ``site/public/.htaccess``

Set Git ignores for all University Dependencies. This includes plugins, modifications, and non-moodle specific resources that exist on the server.

---

#### UN-4   Add Matt Crowder Lumi Auth Hook
Jira Reference: [UN-4 Add Matt Crowder Lumi Auth Hook](https://jira.labtechsoftware.com/browse/UN-4)  
SHA: a5c3785ed8d6a35868bc169f07e40e889087fd2e

__Files Modified:__
* ``site/public/lib/pagelib.php``

Sets hook point for Matt Crowders Lumi Auth Plugin.  This requires ``lumilib.php`` from the lumi plugin directory and begins the process of handling users coming into the university. This patchs injection the authentication check at the same point the system generates page specific variables _(like body class)_

__This placement of the authentication hook is NOT correct and will be revised with the scheduled authentication refactor.__

__Requires__: ``auth module`` Lumi Auth Plugin

---

#### UN-6   Squelch output row for empty tables
Jira Reference: [UN-6 Squelch output row for empty tables](https://jira.labtechsoftware.com/browse/UN-6)  
SHA: a5c3785ed8d6a35868bc169f07e40e889087fd2e

__Files Modified:__
* ``site/public/lib/outputcomponents.php``

By default, when generating a table Moodle's html_writer class outputs a ``<tr>`` with a ``<td>`` containing a colspan equating to the amount of values set in the tables head.  This causes an error with jQuery's datatables plugin, which expects a empty ``<tr>`` in the tables output.  While technically no longer a valid table structure, the patch doesn't cause any issues other than violating HTML standards compliance...

__This patch is only required if the jQuery plugin Datatables is in use__

__Used By:__ LTU Tools

---

#### UN-7   Implement prerequisite check upon self enroll
Jira Reference: [UN-7 Implement prerequisite check upon self enroll](https://jira.labtechsoftware.com/browse/UN-7)  
SHA: a5c3785ed8d6a35868bc169f07e40e889087fd2e

__Files Modified:__
* ``site/public/enrol/self/locallib.php``

On the course enrollment page, when a user is attempting to access a course they are not enrolled in, perform a prerequisites check to see if there are any course that must be completed before they are allowed to enroll.

If the following conditions are met, the user is presented with an enrollment button.  Otherwise, a list of required courses is displayed along with a button to enroll into said require course.

__Enrollment Conditions__: No Prerequisites, Prerequisites Completed, Disaster with Prerequisites class.

__Requires:__ ``local addon`` LTU TOOLS

---

#### UN-10  Allow Managers to enroll as Student in Course
Jira Reference: [UN-10 Allow Managers to enroll as Student in Course](https://jira.labtechsoftware.com/browse/UN-10)  
SHA: a5c3785ed8d6a35868bc169f07e40e889087fd2e

__Files Modified:__
* ``site/public/enrol/self/locallib.php``

When enrolling a user into a course, this modification checks the users groups and permission from a custom database populated by ``lumi auth plugin``. In this case, if the user is a Group Overseer they are granted the ability to view their own companies overall grades, additionally they are enrolled as a Student so their grades can also be tallied and count towards certifications.  If the user has no special privileges their status is simply tracked and reported upstream.  Both enrollments still must fully complete a course in order to receive credit.

__Enrollment Conditions__: Groups set by ``lumi auth plugin``

__Requires:__ ``auth module`` Lumi Auth Plugin

---

#### UN-23  Query timestamp created delay in displaying enrolled courses
Jira Reference: [UN-23 Query timestamp created delay in displaying enrolled courses](https://jira.labtechsoftware.com/browse/UN-23)  
SHA: a5c3785ed8d6a35868bc169f07e40e889087fd2e

__Files Modified:__
* ``site/public/lib/enrollib.php``

Query exists in moodle core function (enrol_get_my_courses) that caches DB response for 1 minute. This may cause a delay in autoenrolled courses appearing when first hitting the "My Courses" page, or any page that lists the current enrolled courses. Removing the round on the timestamp value resolved the issue, but forces a full query on each page view. Will monitor performance to check how big of a hit this is.

---

#### UN-00  Redirect to CP on Logout
SHA: f264359e6fd9c5eaaae78f796293833de351ed45

__Files Modified:__
* ``site/public/login/logout.php ``

When logging out, redirect to the Partner Portal

---


#### UN-00  Add dependency library SwiftMailer  
SHA: f264359e6fd9c5eaaae78f796293833de351ed45

__Library Created:__
* ``site/public/lib/swiftmailer``

Needed the ability to forge emails to seem as if they were sent from a specific user.  This allows tickets to be created on specific boards that come from the proper contact in University/CW, and not a personal unknown email address.

---

#### Needs Fixed
* UN-47         Merged Groups Fix  _Dirty - includes fix for UN-6_

#### Undocumented
_These just fix third party issues or suppress moodle stupidity notices and warnings, no big deal_
* UN-55         Replace Logging Events
* UN-47         Replace Deprecated MySQL Calls
* UN-00         Unset object warning suppression
* UN-00         Suppress notice - invalid index - mnethostid
* UN-52         Suppress Output Doctype Notice



#### Forked from Moodle Core
* My Course
* Page LTU
* LTU Topics

#### Forked from External Source
* Certificate

#### Internally Developed

* LTU Base
* Teachers Aid
* Lumi
* Unity Wrapper
* Unity Ads
* LTU Tools
* Shortcodes
