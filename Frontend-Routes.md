# User-facing routes

## `/login`

This page displays a log in form

### Log in page

* `GET /login`
* `POST /login`

## `/signup`

This page displays a signup form.

### Sign up page

* `GET /signup`
* `POST /signup`

## `/new-business`

This page displays a form where logged-in users can add new businesses to the site.

### New business page

* `GET /new-business`
* `POST business/new-business`

## `/business/:businessId/:userId/edit-business`

This page displays a form where logged-in users can edit the details of businesses that they own.

### Edit business page

* `GET /business/:businessId/:userId/edit-business`
* `POST /business/:businessId/:userId/edit`

## `/`

Displays a page of with a search bar to search for and filter businesses, and a navigation bar with links to the home page, login form, sign up form, and users list if users are not logged in. Users that are logged in will instead see links to the home page, the user list page, the add business form, and the a logout button instead of the login form link. There will also be a footer present with links to the project author's Github and Linkedin pages. The navigation bar and footer will persist across all pages. Upon submitting a search term into the search bar, a list of businesses that contain the search term as a substring in any of their fields will render underneath the search bar in a scrollable container. each search result will contain the name of the business, the average rating of all reviews for that business if any have been submitted, the address (state, city, zipcode) and phone number for that business. The business name in each of the search results will be a link to the page for that business, where users will be able to add reviews for that business if they are not the owner of that business, and they will be able to edit the details of that business or delete it altogether if they are the owner of that business.

* `GET /`
* `GET /business/`

## `/business/:id`

This will render a page for the given business that will include general information about the business along with a list of reviews for that business (if any have been created). Logged in users will have the option of submitting, editing, or deleting reviews they have posted for this business. If the logged in user is the owner of that business, there will be delete and edit buttons right underneath the business details for users to edit any information about the business or delete the business altogether. Logged in users will see an add review button at the bottom of the page if they have not already submitted a review for the business page they are on. Upon clicking that button, a form will render inside the reviews container, pushing all the reviews down, and in the form users will be able to select a 1-5 star rating for the business, and they will also be required to share some feedback/ comments regarding their experience. Once the user has submitted their review, the page will re-render and include their recently submitted review at the top of the container for the reviews, as they are sorted in reverse-chronological order.

* `GET /business/:id`
* `POST /business/:id`
* `GET /review/:businessId/`
* `POST /review/:businessId/:userId/add`
* `POST /review/:businessId/:userId/edit`
* `DELETE /review/:businessId/:userId/delete`
* `DELETE /review/:businessId/delete`


