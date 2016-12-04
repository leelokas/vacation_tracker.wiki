# Non-functional requirements

**The verified requirements are linked to explanations**

* The application should have 0 CSS mistakes according to [CSS Validator](https://jigsaw.w3.org/css-validator/validator.html.en).
* The application should scale 100% with desktop, tablet and mobile screen sizes
* **[Vacation can be planned with minimum 7 clicks or under 2 minutes](https://github.com/leelokas/vacation_tracker/wiki/Non-functional-requirements#7-clicks-to-sending-in-a-vacation-request)**
* The application should support the latest web browser (Chrome v53.0+ and Firefox v48.0+ ) versions.
* XML file download will not take longer than 5 seconds under normal conditions (Internet speed >15.0 Mbps).
* If the input data format changes, the developer will be able to make the required changes in < 20 person-hours (Extensibility)
* **[A new user should be able to learn the application under 30 minutes. (Ease of Use)](https://github.com/leelokas/vacation_tracker/wiki/Non-functional-requirements#ease-of-use)**
* The application should work 95% of the time. (Reliability)
* **[Only authorized users are allowed to use the application. (Security)](https://github.com/leelokas/vacation_tracker/wiki/Non-functional-requirements#security)**
* **Initial architectural choices should be JHispter with AngularJS and Spring boot.**
* A filtering to get all vacations of all users of a span of a year will not take longer than 5 seconds under normal conditions (Internet speed >15.0 Mbps).
* Emails should be sent with a latency of no greater than 15 minutes.
* **[The application should notify the user with an warning message if they haven't planned a vacation with 14 consecutive days for the current year.](https://github.com/leelokas/vacation_tracker/wiki/Non-functional-requirements#warning-message)**

#### Ease of use
Ease of use requirement was tested on several Reach-U employees. The testers were given a laptop with the application running and were told to do various tasks as a regular user:  
1. Create a vacation request and send it to the manager for confirmation  
1. Create (and end) a sick leave request  
1. Download data about the requests that they found interesting  
They were also told to pretend to be managers and admins (i.e log in with admin user):  
1. Confirm a vacation request  
1. Create/Edit User  

All testers managed the tasks required of them. However, several improving points were pointed out by the testers.
* Notifications should be available longer (several testers couldn't read them through, before the messages disappeared). This shall be implemented with task #111  
* There should be information that you're supposed to send the request for confirmation after editing a request as well as when creating a request. Also implemented with task #111  
* One tester thought the colours of the buttons (Edit, Delete, etc) were too bright and colourful and didn't match the colour scheme. We decided against changing the colours as of this point.  
Overall the test users found the application to be easy to use and everyone managed to pass the tests with less than 12 minutes.

#### Security
Security was tested when we tried to use the API with Jmeter without logging in. No requests gave out any data. The /register page was also removed from the code, so that the users wouldn't be able to create their own accounts.

#### Warning message
Warning message was implemented with task #91

#### 7 clicks to sending in a vacation request
For some reason uploading pictures in github wiki isn't really working for me, so pictures of the 7 clicks can be found [here](https://drive.google.com/file/d/0By3gXfob7ONlUXd1cU1LelRySlk/view?usp=sharing)