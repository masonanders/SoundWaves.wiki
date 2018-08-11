### Bugs

### Tricks
* I needed a way to check if a username had been taken before navigating to the password input on the sign-in/sign-up form. I wanted it to be modular for future uses so I wrote an ajax call that sent an object with a key/value pair to the backend users index route which queried the database for, I added a special keyword that would return all users if present.

* I wrote a vanilla javascript method that would ghost-type in the username and password for the demo user. It was a function that received a string and sent it with a `setTimeout` function that would pull a character from the string and return it then call itself if the string was not empty.

* I made an errors component that would render errors from any slice of state that I passed to it along with a `customErrors` slice of state with dispatch actions that I could call from any component with the function in it's state. 