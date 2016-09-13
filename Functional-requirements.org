# Functional requirements

There are four types of user roles: ‘user’, ‘manager’, ‘accountant’ and ‘admin’. Manager, accountant and admin also have the user role.   
1. Users should be able to log in with their Reach-U LDAP account  
1. Admin should be able to assign roles to users
     1. Admin should see a list of all users  
     1. Admin should be able to assign roles to all users  
     1. Admin should be able to assign all users to their respective managers  
3. Users should be able to send in a request for a vacation  
     1. There should be 4 stages to every vacation request  
         1. “Saved” - vacation request is saved but not visible to others  
         1. “Sent” - vacation request is saved and sent for confirmation to his/her manager  
         1. “Planned” - vacation request is confirmed by the manager and visible in the vacation overview.  
         1. “Confirmed” - vacation request is confirmed by an accountant  a week prior to the start date.  
1. The user should be able to choose from 6 different vacation types when planning  
     1. “Paid”  
         1. 28 days per year as set by the Estonian law  
         1. If the employee has been working for the company for less than a year the number days are calculated as followed: calendar days the person has worked for the company / calendar days of the year * 28  
         1. Of the 28 days, 14 days have to be consecutive   
     1. “Unpaid”  
     1. “Sick leave”  
     1. “Study leave”  
         1. Employee can take 30 days of study leave a year  
         1. If the employee is graduating from college/university, they are entitled for 15 extra vacation days  
     1. Pregnancy and maternity leave  
     1. Parental leave  
1. Users should be able to choose whether they want their vacation pay when the vacation starts or with their next salary
1. The application should send out e-mails whenever a vacation request reaches a certain stage  
     1. Users receive an e-mail when their vacation is “Sent”, “Planned” or “Confirmed”  
     1. Users receive an e-mail when one of their subordinates’ request reaches “Sent” state  
     1. Accountants receive an e-mail when a vacation reaches the “Planned” state  
1. Users should be able to see their remaining “Paid” vacation days  
     1. The vacation days remaining until the end of the year  
     1. The vacation days earned by the current date   
1. Users should be able to see an overview of co-workers’ planned vacations   
1. Users can sort and filter vacations list  
1. Accountants should be able to export the vacations of their selected users and/or time period in XML  
     1. Accountants are able to select all the vacations from the overview table with ‘select all’ option  
     1. Accountants are able to select vacations from the overview table individually  
     1. There is an export button available to accountants in the overview table  
 