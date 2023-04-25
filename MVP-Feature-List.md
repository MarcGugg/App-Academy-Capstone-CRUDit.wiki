# MVP Feature List
CRUDit is a website for people to join communities in which they can post all about 
and discuss common interests with like-minded people, interacting with their posts by liking, disliking, and commenting 

# 1. New account creation, log-in/out, and demo user log-in/out
* Users can sign up, log in, and log out.
* Users can use a demo account to try the site
without making their own account.
* Whether or not they are logged in, users will be directed to 
the home page, where they will see various posts from many different communities,
or SubCRUDits.
* Should they so choose, a user can create a new SubCRUDit for people
to discuss a particular topic or interest.
* users cannot use a number of features if not logged in
(liking/disliking, posting, commenting, SubCRUDit creation, following).

# 2. Hosting on Render
* Site will be hosted on render
# 3. Posts
* Logged in users can submit posts to a SubCRUDit of their choosing
* Logged in users can edit and delete their posts. Owners/moderators of
the subCRUDit to which it was posted reserve the right to delete said post as well
* All users can view other users posts, even when not logged in

# 4. SubCRUDits
* Logged in users can create, edit, and delete their own SubCRUDits
  - editing consists of changing the name, description, and moderators of a
    given SubCRUDit (moderators when implemented)
* All users, whether logged in or not, can visit all SubCRUDits

# Future Features

# 5. Comments
* Logged in users can comment on posts
* Logged in users can edit and delete their own comments
* All users can view comments on a post, even when logged out

# 6. Following
* Logged in users can follow and unfollow subCRUDits
* Logged in users can follow and unfollow other users
* Logged in users can view the users and subCRUDits they follow
   - When following is implemented, a logged in user's homepage will be populated
    by posts from users and SubCRUDits that they follow, rather than a random assortment

# 7. Liking
* Logged in users can like/dislike posts and comments
on `users/:userId/likes` and `users/:userId/dislikes`
* Users can view posts they've previously liked and disliked, respectively

# #8. Moderation
* Subs can have moderators who can delete posts from a sub

