# Welcome to the ASE-lab-Assignment-9-team-2-2 wiki!
## Objective : Create a login page using PUG Template Engine, display details of user by retrieving from Cookie in NodeJS, Load CSS files using express.static() method and need a UI.

## Contribution
### D.Vamsi - Class Id 9 :20%
### Goutham G - Class Id 11 : 80%
`
***
`
## First we have a login page 
### It contains two input fields for username and password and a submit button . 
![](https://github.com/gouthamgandreddi/ASE-lab-Assignment-9-team-2-2/blob/master/screenshots/image%201.png)

### Additionally validations are also handled -  a error message will be sent from server to client and displayed if the user is not registered
![](https://github.com/gouthamgandreddi/ASE-lab-Assignment-9-team-2-2/blob/master/screenshots/image%202.png)

## Home Page
### If the user details are valid , we will set the cookie values for username and password and render a new Homepage which will display the username value which was set at the server side and sent to client , and the client now takes the cookie value passed to it and displays it. in this pug page we have included image,css,form handling.  
![](https://github.com/gouthamgandreddi/ASE-lab-Assignment-9-team-2-2/blob/master/screenshots/image%203.png)

### A **"getuser Info"** button is available, which upon clicking will get route to /userinfo at server and get the password details, which were set using cookies. this is now captured and rendered in the view.
![](https://github.com/gouthamgandreddi/ASE-lab-Assignment-9-team-2-2/blob/master/screenshots/image4.png)
  