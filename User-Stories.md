## Splash Page
* On entry into the site, I want the splash page to include a large 'featured guitars' section with a 'Shop Now' button
* I want small details on shipping and warranty below the featured section
* Below that, a 'Shop by Category' section that will display images and links based on the guitars type i.e acoustic, electric, bass.
* Below that, three boxes that show different featured guitars. All with a 'shop now' button that will lead the user to either the detail page or the filtered results page
## User Authorization / Navigation
* The navigation and footer components will be displayed throughout the entire website
* As an unauthorized user, I should see all of the details in navigation, but the profile dropdown button will only contain 'log-in' and 'sign up' and there will be no cart icon.
* Login will take in email and password. Will validate on incorrect data
* Signup will take in first name, last name, email, password, and password confirmation
* As an authorized user, the dropdown menu should contain my name, email, a link to create a new product, a manage products page, and a button to sign out. The cart icon will be displayed next to the profile dropdown button when a user is authorized properly
* I want the navigation bar to have links that direct the user to 'electric', 'acoustic', 'bass', and 'accessories'(if time permits").
## Filtered Results
* There are no differences between an unauthorized or authorized user on this story
* Any filtered results page will display guitars for sale that fit the 'featured-guitar' categories
* No matter the criteria, all pages will be displayed the same.
* Displayed in a grid, the guitars should each display an image, the make, the year and model, and finally the price
* Clicking a guitar option will direct the user to the guitar's detail page.
## Guitar Detail page
* On this page, the 'Add to Cart' button will add the guitar to the users cart. An unauthorized user will be prompted to create an account.
* The guitar detail page will display the guitars images using a carousel 
* Price, year, title, make, model, and 'add to cart' will be displayed immediately to the right of the guitar images.
* Below all of this, there will be a description section.
## Review a guitar
* An authorized user can create, edit, and delete a review on a guitar's detail page.
* The user should see that review after submission without a page refresh.
* A user cannot review their own guitars.
## Shopping cart
* An authorized user can add a product to the shopping cart with a click of the 'add to cart' button in a guitar's detail page
* A user's shopping cart will display a list of their items. Each will include year, make, model, price, and an image. 
* The user can adjust how many of each product they would like
* A user can remove a guitar from their shopping cart
* Finally a checkout button. This button will lead to a 'Thank you for you order message," followed by a redirect to the home page.
## Manage Guitars page
* An authorized can click on the manage products link in their dropdown menu and be taken to a page that displays their owned products
* The authorized user can update and delete their existing products
* Update will have the same form as create 
* This page will also have a 'sell you guitar' button
## Creating a listing
* After clicking the 'sell your guitar' button, the user will be directed to a form that let's them post a guitar for sale
* This form should include year, make, model, guitar type, body shape/style, wood type, color, pickup type, joint, fretboard wood, fret count, inlays
* These categories can be used to display featured guitars based off of a certain category from the form
* The form will have all of the normal validations and use many preselected answers for the user.
* On submission, the user will be directed to the posting detail for their guitar. 
