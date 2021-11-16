## User
* As an unregistered user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the /register page:
  * I would like to be able to enter my first name, last name, email, username, and preferred password on a clearly laid out form.
  * I would like the website to log me in upon successful completion of the sign-up form.
  * So that I can seamlessly access the site's functionality
  * I would like the option to be able to edit my profile after creation such as password change or email.
* When I enter invalid data on the sign-up form:
  * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
  * So that I can try again without needing to refill forms I entered valid data into.

## Events
* As an authorized user, I can:
  * View all events.
    * There is a calendar board on the home page. 
    * All the events of mine displayed on the board, distinguished by difference color.
  * Create new event. 
    * By clicking the `Create event` button in the home page, a form should pop up. 
    * The form has theme field.
    * The form has start time field.
    * The form has end time field.
    * The form has city field.
    * The form has state field.
    * A new event should be created by clicking submit button. 
  * Edit an existed event.
    * Edit button should be accessed in view event detail modal.
    * User can click the edit button.
    * All fields in the event detail page is editable. 
    * User can change start time, end time, city, state and theme.
    * After editing, the event get updated by clicking update button.
  * Delete an existed event.
    * Delete button should be accessed in view event detail modal.
    * By clicking delete button, the specified event should be deleted from database.
## RSVP
* As a logged in user, I can:
  * View all my rsvp on the calendar
    * Every rsvp should display on the calendar board, distinguished by difference color.
  * Create a new rsvp:
    * When I click on an event, I can register that event by click RSVP button.
    * I should choose a status of my rsvp. The status can be maybe, no or yes. 
  * Edit a rsvp:
    * When I click on the Edit button on event detail modal, I can click the edit button.
  * Delete my comment from an image
    * When I click on the Delete button below the comment, the comment should be permanently removed from the image		
  * Delete another user's comment from my image
    * When I click on the Delete button below the comment, the comment should be permanently removed from the image
  * Like a comment on an image
    * When I click on the heart button to the right of the comment, its color should change to red, indicating that I have liked the comment
      * The total number of likes for the comment should increase by 1
  * Remove my like from a comment 
    * When I click on the red-colored heart button to the right of the comment, its color should change to white, indicating that I have removed my like from the comment
      * The total number of likes for the comment should decrease by 1

## Likes

* As an unregistered user 
  * I would like to see posts with a ‘like’ counter to know how much recognition and traction the post has gotten.
* As a registered user
  * I want to see specific users that liked what content if I choose to do so
  * I should be able to give a content my seal of approval or like through a visible button close to the post interaction area.
  * If I accidentally liked a content I want to be able to remove my like making my like a unique count.


## Following

* As a registered user 
  * I want the option to follow other users. 
     * Clicking on a users follow button will follow that user.
     * Once a user is followed any new post made by them will appear on my Photo Feed. 
 


## Photo Feed

* As a registered user, I want posts made by anyone that I am following to populate my Photo Feed. 
   * Selecting a photo from my feed will give me options to like or comment.
