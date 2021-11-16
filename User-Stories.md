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
    * I can change my status of rsvp.
    * The status of this rsvp can changed when I click the update button.

## Photos

* As an unregistered user 
  * I would like to view all photos of events as well as comments in the event detail page.
* As a registered user
  * I can upload photos to the event I host or participant.

## Searching

* As an unregistered user
  * I can search all events by city name.
     * Clicking on the searching bar in the searching page.
     * Type in the city name I want to search, then click return button
     * All the events hosted at that city should displayed on the webpage.
  * I can search all events by theme.
     * Clicking on the searching bar in the searching page.
     * Type in the theme I want to search, then click return button
     * All the events with that theme should displayed on the webpage.
 
