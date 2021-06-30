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

## `/`

Displays a page of with a split search bar and four business categories underneath that search bar. Page will also contain a navigation bar with links to both the login and sign up forms. One of the search bars on the home page will be for searching for specific businesses / service providers, while the second search bar will be for specifying a location, in order to narrow down search results to ones that are near or around the specified location. After logging in, the login and sign up buttons will be hidden, and instead be replaced with an icon containing the user's profile image. If the profile image is clicked, a menu will be displayed with a logout button, and some basic user information.

* `GET /`


## `/businesses`

This page contains a list of businesses that have registered on the site. The page will be divided into three sections, a left, center and right hand section. The left hand section will contain search filters such as business and service type to narrow down the search result. The center section will be a list of all the businesses that match the user's search, and for each business there will be a phone number, address, and average rating. On the right hand side will be a map that will have it's focus set to show the location of all the businesses that were returned from the search query. The Google maps API will be used to render this view.

* `GET /businesses`
* `GET /businesses/search/<query>`
* `POST /businesses/search/<query>`

## `/business/:id`

This will render a page for the given business that will include more information about the business not present on the search page, like hours of operations, and will also include a list of reviews for that business. Logged in users will have the option of submitting, editing, or deleting reviews they have posted for this business.

* `GET /business/:id`
* `POST /business/:id`
* `GET /business/:id/review/:user_id`
* `GET /business/:id/review/:user_id/edit`
* `DELETE /business/:id/review/:user_id/edit`

## `/business/:id/review/`

This will render a page containing a review form so that logged in users may submit a review for a given business. There will be a radio button menu so that users can rate a business anywhere from 1 to 5 stars, with a text field right underneath it for writing the actual review. Upon submission of a review, users will be redirected to the business' page.

* `GET /business/:id/review`
* `POST /business/:id/review`
