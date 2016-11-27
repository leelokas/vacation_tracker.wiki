# Non-functional requirements

**The verified requirements are in bold**

* The application should have 0 CSS mistakes according to [CSS Validator](https://jigsaw.w3.org/css-validator/validator.html.en).
* The application should scale 100% with desktop, tablet and mobile screen sizes.
* **Vacation can be planned with minimum 7 clicks or under 2 minutes.**
* The application should support the latest web browser (Chrome v53.0+ and Firefox v48.0+ ) versions.
* XML file download will not take longer than 5 seconds under normal conditions (Internet speed >15.0 Mbps).
* If the input data format changes, the developer will be able to make the required changes in < 20 person-hours (Extensibility)
* The new user should be able to learn the application under 30 minutes. (Ease of Use) 
* The application should work 95% of the time. (Reliability)
* _**Only authorized users are allowed to use the application. (Security)** (/register page should be removed, then completely verified, currently jmeter requests against API give no results)_
* Initial architectural choices should be JHispter with AngularJS and Spring boot.
* A filtering to get all vacations of all users of a span of a year will not take longer than 5 seconds under normal conditions (Internet speed >15.0 Mbps).
* Emails should be sent with a latency of no greater than 15 minutes.
* The application should notify the user with an warning message if they haven't planned a vacation with 14 consecutive days for the current year.