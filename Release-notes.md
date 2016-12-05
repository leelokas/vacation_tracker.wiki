## 4th iteration
**Vacation tracker application** is located at https://demo.reach-u.com/vacation/#/  
**Jenkins** is located at https://demo.reach-u.com/jenkins/

**NB!** As of this iteration, the application cannot be run locally due to the active directory login implementation (if you want to run the application locally, comment out line 63 in com.reach_u.vacation.config.SecurityConfiguration)

### Features:

* Request detail view is now in a modal like create new view
* In Overview, User management and My vacations tab, filtering is now supported
* Selecting vacations in Overview tab and exporting them is now supported
* Users with the accountant role also see 'payment type' in overview, users without accountant role do not
* Vacation download is now available to all users
* Some bugfixes
* Active directory login is now integrated
* Calculations for remaining vacation days are now implemented and displayed under My vacations tab
* The information to accountant is sent in one 'bulk' e-mail with the xls file on Mondays, UC-6 was updated to reflect the iteration 3 scope changes
* Comments were introduced, but not yet completed
* Application is now available in Estonian
* Study leave calculations are now implemented and displayed under My vacations tab (if the user has any study leave type vacations)
* Several new tasks were made to Roadmap about improving current features

### Scope changes:

### Bugs:
[Bugs](https://github.com/leelokas/vacation_tracker/issues?q=is%3Aopen+label%3ABug)

### Future:
[Final demo tasks](https://github.com/leelokas/vacation_tracker/milestones/Final%20Demo)  
[Roadmap](https://github.com/leelokas/vacation_tracker/milestones/Roadmap)

## 3rd iteration
**Live environment** is located at http://95.85.40.120:8080/#/  
**Reach-u environment** is located at https://demo.reach-u.com/vacation/#/

Features:
* Default vacation request values
* Field validation when creating request
* Different request flow when creating SICK_LEAVE request (request is automatically confirmed, end date can be added later, start date can be in the past)
* When manager doesn't have manager, requests don't have to be confirmed
* Vacation overview list filtering
* Design changes
* File export support (currently empty file, as not yet decided what should be in the file by the customer)
* Vacation confirmation/rejecting 
* Cancelling vacation request
* Deleting vacation request

Scope changes (information from the customer received too late to be implemented in this iteration):
* Instead of JIRA integration, customer requested an alternative (not all users have JIRA account, would be too expensive to buy licence for just the vacation app access) - now integration planned with Reach-u Active Directory ((required a new environment setup))
* Instead of e-mails whenever a user reaches Confirmed stage, accountants requested bulk e-mail system ((will be implemented in the new iteration))
* Export's importance dropped significantly as accountants said they prefer bulk e-mails to file downloads (accountant tested, and SAF import cannot be done)

### Bug(s):
[Bugs](https://github.com/leelokas/vacation_tracker/issues?q=is%3Aopen+is%3Aissue+label%3ABug)

### [Overview of 3rd iteration tasks](https://github.com/leelokas/vacation_tracker/projects/1)
### [Overview of 4th iteration tasks](https://github.com/leelokas/vacation_tracker/projects/2)


## 2nd iteration

**Live environment** is located at http://95.85.40.120:8080/#/

Features: 
* New User is able to register new account and get account activation e-mail
* Users can login / logout
* Users can create new vacations
* Users can see their vacations on My vacations page
* Users can see their co-workers' vacations (in planned stage) on Overview page
* Users can edit their vacations
* Users can delete their vacations
* E-mails are sent out when vacation stages change

### Bug(s):
[Bugs](https://github.com/leelokas/vacation_tracker/issues?q=is%3Aopen+is%3Aissue+label%3ABug)

### Upcoming tasks related to the main use scenario (creating vacation requests):  
[Saved stage](https://github.com/leelokas/vacation_tracker/issues?utf8=%E2%9C%93&q=is%3Aopen%20is%3Aissue%20label%3A%22Stage%201%22%20)  
[Sent stage](https://github.com/leelokas/vacation_tracker/issues?utf8=%E2%9C%93&q=is%3Aopen%20is%3Aissue%20label%3A%22Stage%202%22%20)  
[Planned stage](https://github.com/leelokas/vacation_tracker/issues?utf8=%E2%9C%93&q=is%3Aopen%20is%3Aissue%20label%3A%22Stage%203%22%20)  
[Confirmed stage](https://github.com/leelokas/vacation_tracker/issues?utf8=%E2%9C%93&q=is%3Aopen%20is%3Aissue%20label%3A%22Stage%204%22%20)

