# Readme

### User Story

* As a Project Manager, I want to see a completed Readme file so that I can understand more about your project. 


### Acceptance Criteria


- [ ] Readme located at the root of your project has been updated with info from the wiki.  



# ***Replace default favicon File***


### **User Story**


* As a Project Manager, I want to see an updated favicon so that I can easily identify your application in a list of tabs. 


**Acceptance Criteria**


- [ ] Favicon has been updated from the default icon provided by the project starter.


# ***Deploy for the first time***


### **User Story**


* As a Developer, I want to deploy my starter app to Heroku so that I can make sure I can deploy changes consistently. 


### **Acceptance Criteria**


- [ ] The cloned starter app has been deployed to Heroku.



# ***Create About Links on the Home Page***



### **User Story**


* As a Developer, I want to display links to my GitHub and LinkedIn profiles so that prospective hiring managers can learn more about me after looking at my project. 


### **Acceptance Criteria**

- [ ] Links to your LinkedIn and GitHub profiles should appear on the homepage of your application 


# ***Sign Up Functionality***

### **User Story**

* As a User, I want to create an account so I can use the website. 

### **Acceptance Criteria**

* On Splash Page there is a signup button
* After clicking signup you get redirected to a signup form
* After filling out the signup form and clicking signup button you are redirected to your home feed page

# Log in

### User Story
* As a registered user, I want to be able to login and access Fitstagram

### Acceptance Criteria

* On Splash Page there is a login button
* After clicking login you get redirected to a login form
* After entering credentials and submitting, you get redirected to your home feed page

# Demo User

### User Story

* As an unregistered user, I want to be able to demo Fitstagram

### Acceptance Criteria

* On Splash page there is a demo button

* After clicking demo button, you are logged in as a demo user and redirected to the demo user home feed page

# Log Out
### User Story
* As a registered and logged in user, I want to be able to log out of Finstagram
### Acceptance Criteria
* A registered and logged in user has a profile button, clicking on that profile button will display a drop down with the logout button
* Clicking the logout button will log out the user and redirect them to the splash page

***

# Posts
### User Story
* As a registered and logged in user, I want to be able to create a new post, edit the caption and delete the post

### Acceptance Criteria

* On the navbar, there is a plus sign
* Clicking that button will display a modal to submit a new post, which includes 1 or more photos and a text caption
* Entering the information and submitting the new post will add the post and redirect the user back to their home feed page
* On each of the user's post there will be a clickable icon
* Clicking this icon will give the option to edit or delete the post
* Clicking the edit button will display an edit caption modal
* Entering text into this field and submitting will update the caption, close the modal and re-render the page with the updated caption
* Clicking the delete button will display a modal to verify deletion
* Verifying deletion will delete the post, and re-render the user home feed page

***


# Comments
### User Stories
* As a registered and logged in user, I want to be able to comment on other user's posts, edit my comments, and delete my comments
### Acceptance Criteria
* On each post, there is an empty box that has a submit button
* Entering text into this box and submitting will re-render the page with the added comment
* Owner of the comment will display an icon on hover, clicking this icon will display options to edit or delete comments
* Clicking edit will dislpay a modal to edit the comment
* Entering text and submitting will update the comment, close the modal and re-render the page with the updated comment
* Clicking the delete button will display a modal to verify deletion
* Verifying deletion will delete the comment and re-render the page

***

# Search
### User Stories
* As a registered and logged in user, I want to be able to search for other users

### Acceptance Criteria
* On every page, there will be a search bar in the navbar
* Entering text and submitting this field will redirect to a results page
* Results displayed will show other users that match the search field entry


***

# Follows
### User stories
* As a registered and logged in user, I want to be able to follow other users and have their posts populate my main feed
* As a registered and logged in user, I want to be able to see who I follow on the right hand side of my main feed
### Acceptance Criteria
* On each user page, there will be a follow button
* Clicking this follow button will add the user to the follows list displayed on my main feed
* Each of the displayed followings will be a link, clicking this link will redirect me to the user's profile page
