## Users

***
### **Sign Up**
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
- on /signup page:
  * enter email, username, and create password on a form
  * website should log me in on successful account creation
- when invalid data is entered on the signup form:
  * website should inform me of the missed validations, and repopulate the form with the already valid entries I made 
    (except password)

### **Log in**
 * If I have an account, I should be able to log in via log-in form
 - when on /login page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log-in form.
  
  - If I enter invalid data in the login form:
    * website should inform me of the missed validations, and repopulate the form with the already valid entries I made 
    (except password)

### **Demo User**
* I should be able to click a demo user button on the login/signup page which will allow me to 
  visit the site as a guest and test the site's functionality without making my own account

### **Log Out**
* When logged in, I want to be able to log out via log out button
  - on any page of the site

# SubCRUDit

***
**All SubCRUDits**

***
* All subCRUDits should list all posts made to it by its member users
  - I should be able to click on any of these posts to view and interact with them
    - comment
    - like, dislike (when implemented)

 
### **Create SubCRUDit**
When on the `/` (home) page
* When logged in, I should be able to create my own new SubCRUDit, of which I will be the owner

### **Viewing SubCRUDits**
on `/subcrudits/:subId`
* Whether or not I am logged in, I should be able to view any SubCRUDit by searching for it /
clicking its name

### **Updating SubCRUDit**
on `/subcrudits/:subId`
* I should be able to change the information of a SubCRUDit that I own
   - change name/description, add/remove moderators(when implemented), delete posts/comments(comments when implemented)

### **Deleting SubCRUDit**
on `/subcrudits/:subId`
* I should be able to delete a subCRUDit if I am the owner
   - this will delete all posts on it



# Posts

### **Creating Posts**
on `/subcrudits/:subId`
* When logged in, I should be able to create a post to that subCRUDit
  - I should be able to click a button, which will take me to a form
    at `/subcrudits/:subId/post`,
    where I will fill out a post header and text body, then click
    a submit button to post to the subCRUDit

### **Viewing Posts**
on the `/` (home) page
* Whether logged in or out, I should see posts from various subCRUDits

on `/subcrudits/:subId`
* Whether logged in or out, I should see posts from this subCRUDit

on the `/posts/:postId` page
* I should see the content of the post and the comments if there are any

### **Updating Posts**
on the `/posts/:postId` page
* If I am logged in and the author of a post, I should be able to click an edit button
  and edit the content of a post

### **Deleting Posts**
on the `/posts/:postId` page
* If I am logged in and either the author of a post, a moderator in/the owner of the SubCRUDit to
 which it was posted, I should be able to click a Delete Post button to delete the post
