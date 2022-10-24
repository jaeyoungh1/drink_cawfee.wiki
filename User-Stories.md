## Users
### Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the /signup page:
    * I would like to be able to enter my email and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.
### Log in
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the /login page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
* When I enter invalid data on the log-up form:
  * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.
### Demo User
* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the /signup or /login pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.
### Log Out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to the home page.
      * So that I can easily log out to keep my information secure.
 
## Coffee
### Create Coffees
* As a logged in user that is an authorized curator for Cawfee, I want to be able to curate a new coffee that can be purchased by other users.
  * When I'm on the /coffee page:
    * I can create a new Coffee listing.
      * So that I can share my coffee findings and recommendations with everyone.
### Viewing Coffees
* As a logged in or logged out user, I want to be able to view all of Cawfee's curated Coffees.
  * When I'm on the /coffee/ page:
    * I can view all of the curated coffees available for me to purchase, including their price.
      * So that I can explore and purchase curated third wave coffees.
* As a logged in or logged out user, I want to be able to view a specific Coffee and its associated Review Images.
  * When I'm on the /coffee/<int:id> page:
    * I can view the details of the Coffee
      * So that I can know where my coffee is coming from, how it was made, what it tastes like, and how much it costs.
### Updating Coffees
* As a logged in user that is an authorized curator for Cawfee, I want to be able to edit the coffees I have curated by clicking an Edit button associated with the Coffe anywhere that Coffee appears.
  * When I'm on the /coffee/<int:id> page:
    * I can click "Edit" to make permanent changes to the Coffees I have curated.
      * So that I can fix any errors I made when listing the Coffee.
### Deleting Coffees
* As a logged in user, I want to be able to delete a curated coffee by clicking a Delete button associated with the Coffee anywhere that Coffee appears.
  * When I'm on the /coffee/<int:id> page:
    * I can click "Delete" to permanently delete a Coffee I have curated.
      * So that when the coffee is no longer available for purchase, users are no longer able to see it.
## Cart
### Add to Cart
* As a logged in user, I want to be able to add a new coffee to my cart. 
  * When I'm on the /coffee or the /coffee/<int:id> page:
    * I can add a coffee to my cart
      * So that I can purchase it
### Edit Cart
* As a logged in user, I want to be able to edit the quantity of a coffee I have in my cart
  * When I'm on the /cart page or any page:
    * I can edit the quantity of a coffee I currently have in my cart.
      * So that I can add or subtract the quantity of coffee I plan to purchase
### Viewing Cart
* As a logged in user, I want to be able to view my cart either on its own separate page or quickly on any page I'm on 
  * If I’m a user and I'm on any page:
    * I can click "Cart" icon to view everything I have added to my cart so far 
      * So that I can review what I plan to purchase.
  * If I’m a user and I'm on the cart page:
    * I can view everything I have added to my cart so far 
      * So that I can review what I plan to purchase.
### Deleting from Cart
* As a logged in user, I want to be able to delete a coffee in my cart by clicking a Delete button that appears to anything in my cart.
  * When I'm on the /cart page, or /users/<int:id>/my-coffeees pages:
    * I can click "Delete" to permanently delete a coffee from my cart.
      * So that if can remove my coffee which I no longer intend to purchase from my cart 
## Search/Filter
### Create Search
* As a logged in or logged out  user, I want to be able to create a new search for a coffee.
  * When I'm on the /home page:
    * I can write and submit a new Search.
      * So that I can look for coffeees that are relevant to my interests.
### Viewing Search/Filters
* As a logged in or logged out user, I want to be able to view a selection of the results for my searches for a given coffee.
  * When I'm on the /coffee/ page:
    * I can view coffee from the search/filter results.
      * So that I can see the coffeees that are relevant to my interests
* As a logged in or logged out user, I want to be able to view the filters that an individual coffee falls under
  * When I'm on the /coffee/<int:id> page:
    * I can view the filters that are associated with an individual coffee next to their names
      * So that I can see the filters that are associated with an individual coffee.
