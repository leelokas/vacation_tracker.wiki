#### Deadline: 21.11.2016

### Project to review
### [Pardiralli](https://github.com/pardiralli-dev/pardiralli)

### Comments
* If you write that you have a working CI, why/how is your heroku app out of date?   

* Navbar is not uniform (navbar on main page and navbar on search page are different for example)  

* Error messages (currently a block of red background and text) could look a lot better  

* log out button causes an error

* The code style looks pretty good. Only improvement could be in the usage of comments - good code is self-explanatory. If you don't understand what the code does then you should extract some logic into another methods or use better variable names. For example IndexController.java index(Model model) method has too many unnecessary comments.

### Installation test. 
* No problems, getting the app up and running was very easy on a Linux machine.

### Acceptance test and Code review. 
**Note:** Acceptance test is being run based on the 3rd iteration release notes

#### Search page
* From use case 2 point 3.1 doesn't seem to be implemented yet

#### Insertion page
* No message about the (un)successful insertion appears

* Ducks cannot cost anything other than integers (i.e a cost of a duck cannot be 1.5)

*  User can enter a phone number with letters in it.

* If /search url is opened on 2 tabs then the search_async shares results in tabs. E.g. user pushes "Otsi!" in both tabs -> scrolls to the end in one tab -> cannot scroll to the end in the other tab because /search_async request thinks there are no more search results to show.

#### Statistics page
* It is possible to enter an end date that is before the start date (not just error messages, but disabling dates in the calendar popup or something similar would be good)

* "Kogutud raha" is different and wrong in every page. E.g. when there are 8 ducks bought and the total sum is 56€ then on Home page "Avaleht" the sum is 8€, on Statistics graph the sum is 0.42€ and on CSV file the sum is 1€

#### Main page
* Literally nothing from [3rd iteration main page notes](https://github.com/pardiralli-dev/pardiralli/wiki/III-iteration#main-page) is seen. http://pardiralli.herokuapp.com/ shows just a message 'Praegu on ostmine kinni, vabandame!'
We assume it's because of the settings page functionality of opening and closing the webstore that's not working. Once html is manually changed the webstore becomes visible.

* User can enter a phone number with decimal points, e.g. 0.1234 is a "valid" number.

* Also the user is not able to navigate anywhere else in the app from the main page.

#### Bank links
* Your task managing doesn't seem to be working for you guys. This issue for example: https://github.com/pardiralli-dev/pardiralli/issues/8. The issue was closed. And a **lot** of commits (21) have been done to the issue after that. 

* Definition of done: "The team members all need to agree that a task has been completed with sufficient quality" - if everyone all agreed it was done, why 2 more team members have added commits to it after closing the issue?

#### Settings page
* The open and close buttons don't change the webstore that's supposed to be on the main page. The reason seems to be in IndexController - canBuyRightNow is true only if there exists a Race with no finish date. But the finish field of Race has @NotNull annotation and the admin cannot save a Race with no end date.

* Currently a new race can only be added when there are no open races (but what if the user wants to plan ahead the new race while the current one is still ongoing?)