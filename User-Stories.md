# Users
***
## Sign Up 
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, first_name, last_name, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
    * When I enter invalid data on the sign-up form:
      * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

## Login
  * As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
    * When I'm on the `/login` page:
      * I would like to be able to enter my email and password on a clearly laid out form.
      * I would like the website to log me in upon successful completion of the lob-up form.
        * So that I can seamlessly access the site's functionality
    * When I enter invalid data on the log-up form:
      * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
       * So that I can try again without needing to refill forms I entered valid data into.

## Demo User 
 * As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me 
    to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

## Log Out 
  * As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
    * While on any page of the site:
      * I can log out of my account and be redirected to a page displaying recent FauxTweets.
        * So that I can easily log out to keep my information secure.

## Dashboard + Portfolio
 * As a logged in user
   * I would like to see my portfolio and it's buying power in the account.
   * I would like to see news feed on the dashboard.
 
## Stock Detail 
 * As a logged in user
   * I would like to be able to browse all the stocks that are listed on this platform and can click into the stock's page

## Watchlist
### Create watchlist
 * As a logged in user
   * When I'm on `/` page:
     * I can create a new watchlist
       * So that I can add stocks that I would like to monitor onto the list

### Viewing all watchlist
 * As a logged in user
   * When I'm on `/` page:
     * I can view all watchlist on watchlist bar
       * So that I can see all the list 

### View one watchlist
 * As a logged in user
   * When I'm on `/watchlist/:id` page:
     * I can view  watchlist
       * So that I can view the basic info of stocks that's on the list

### Edit watchlist
 * As a logged in user
   * When I'm on `/` or  `/watchlist/:id` page:
     * I can edit watchlist
       * So that I can rename and change emojis of watchlist

### Delete watchlist
 * As a logged in user
   * When I'm on `/` or  `/watchlist/:id` page:
     * I can delete watchlist that is no longer needed 