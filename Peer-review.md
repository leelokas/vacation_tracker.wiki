#### Deadline: 21.11.2016

### Project to review
### [Pardiralli](https://github.com/pardiralli-dev/pardiralli)

### Code review. 
Pull the code from the source code repository, build it and analyze the source code. List the bugs you found, design issues, antipatterns, inefficient code, etc.
### Installation test. 
No problems, getting the app up and running was very easy on a Linux machine.
### Acceptance test. 
**Note:** Acceptance test is being run based on the 3rd iteration release notes and in the http://pardiralli.herokuapp.com/ environment
#### Search page
From use case 2 point 3.1 doesn't seem to be implemented yet
#### Insertion page
"Partide lisamine" ("Inserting ducks") page exists, but doesn't seem to appear in the navbar (e.g user cannot navigate there on their own, a link has to be provided) (page title is also 'Otsi' instead of something more relevant)

No message about the (un)successful insertion appears

Ducks cannot cost anything other than integers (i.e a cost of a duck cannot be 1.5)

Currently when adding bought items, the count in the main page increases, but I cannot seem to be able to see the ducks in search (only 9 ducks are visible in search)

"Kogutud raha" is different and wrong in every page. E.g. when there are 8 ducks bought and the total sum is 56€ then on Home page "Avaleht" the sum in 8€, on Statistics graph the sum in 0.42€ and on CSV file the sum is 1€

User can enter a phone number with letters in it.

Duck IDs are not unique - it's always 999999

If /search url is opened on 2 tabs then the search_async shares results in tabs. E.g. user pushes "Otsi!" in both tabs -> scrolls to the end in one tab -> cannot scroll to the end in the other tab because /search_async request thinks there are no more search results to show.
#### Statistics page

