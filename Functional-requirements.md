# Functional requirements

There are four types of user roles: ‘user’, ‘manager’, ‘accountant’ and ‘admin’. Manager, accountant and admin also have the user role.   
####1. Users should be able to log in with their Reach-U LDAP account  
#### * Admin should be able to assign roles to users
    * Admin should see a list of all users  
    * Admin should be able to assign roles to all users  
    * Admin should be able to assign all users to their respective managers  
3. Users should be able to send in a request for a vacation  
    1. There should be 4 stages to every vacation request  
        1. “Saved” - vacation request is saved but not visible to others  
        + “Sent” - vacation request is saved and sent for confirmation to his/her manager  
        + “Planned” - vacation request is confirmed by the manager and visible in the vacation overview.  
         “Confirmed” - vacation request is confirmed by an accountant  a week prior to the start date.  
* The user should be able to choose from 6 different vacation types when planning  
** “Paid”  
*** 28 days per year as set by the Estonian law  
*** If the employee has been working for the company for less than a year the number days are calculated as followed: calendar days the person has worked for the company / calendar days of the year * 28  
*** Of the 28 days, 14 days have to be consecutive   
* * “Unpaid”  
** “Sick leave”  
** “Study leave”  
*** Employee can take 30 days of study leave a year  
*** If the employee is graduating from college/university, they are entitled for 15 extra vacation days  
** Pregnancy and maternity leave  
** Parental leave  
Users should be able to choose whether they want their vacation pay when the vacation starts or with their next salary
The application should send out e-mails whenever a vacation request reaches a certain stage  
Users receive an e-mail when their vacation is “Sent”, “Planned” or “Confirmed”  
Users receive an e-mail when one of their subordinates’ request reaches “Sent” state  
Accountants receive an e-mail when a vacation reaches the “Planned” state  
Users should be able to see their remaining “Paid” vacation days  
The vacation days remaining until the end of the year  
The vacation days earned by the current date   
Users who have subordinates should     
Users should be able to see an overview of co-workers’ planned vacations   
Users can sort and filter vacations list  
Accountants should be able to export the vacations of their selected users and/or time period in XML  
Accountants are able to select all the vacations from the overview table with ‘select all’ option  
Accountants are able to select vacations from the overview table individually  
There is an export button available to accountants in the overview table  
 