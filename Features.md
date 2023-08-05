# Spot Features
## Landing Page
* Lists all the spots with preview image, city/state, average rating, spot name, and price
* Each spot tile features a tooltip that follows cursor to show spot name
* Clicks any part of the spot tile to navigate to the spot detail page
* Features infinite scrolling to automatically fetches the spots on the next page when the page is scrolled to the bottom
## Spot Detail Page
* Display spot details including spot name, spot images, host name, average rating, review count, price, spot description, location, and reviews (reviewer name, review time, comment, and review images)
* Features a "Show All Photos" button to show all spot images in a modal if the spot has more than 5 images
* Features a Google map to show the approximate spot location in the form of a circle, whose radius changes when the zoom level of map changes
* Review section displays the reviews with the newest ones at the top, and the oldest ones at the bottom
* Shows a "Post a Review" button for the logged-in users to post reviews if they are not the owner of the spot
* Shows "Update" and "Delete" button under the review for review updating and deletion if the user is the creator of the review 
## Spot Creation Page
* Creates new spots with the provided location, description, title, price, and photos
* City, state, and country fields feature select dropdown with search box
* Features a Google map with a pin to show the spot location based on the country/state/city/address provided. The pin can be dragged to locate the spot if the exact location of spot cannot be found with the provided country/state/city/address. An address suggestion is provided if the the provided country/state/city/address are not accurate or after the pin is dragged and dropped to a new location <br>
**Note: address suggestion is not always available**
* Features a drag-and-drop image uploader to upload spot images. Selected images are displayed below the uploader, which can be removed or set as preview image
* Features a loading spinner when the spot is being created
* All the fields are validated on both frontend and backend
## Spot Management Page
* Lists all the spots owned by the current user with preview image, city/state, average rating, spot name, price, and "Update" and "Delete" button for spot updating and deletion
* Shows "You haven't created any place yet" message if the current user does not own any spot
* Shows a "Create a New Place" button for spot creation
## Spot Updating Page
* Pre-populates the spot information including location, description, title, price, and photos
* Functions similarly as the spot creation page and updated the spot with the updated location, description, title, price, and/or photos
* Features a loading spinner when the spot is being updated
* All the fields are validated on both frontend and backend

# Review Features
## Review Creation Modal
* Creates new review with the provided comment, rating, and images
* Features a drag-and-drop image uploader to upload review images. Selected images are displayed below the uploader, which can be removed
* Rating features a hovering effect
* Features a loading spinner when the review is being created
* All the fields are validated on both frontend and backend
## Review Updating Modal
* Pre-populates the review information including comment, rating, and images
* Functions similarly as the review creation modal and updated the spot with the updated comment, rating, and/or images
* Features a loading spinner when the review is being updated
* All the fields are validated on both frontend and backend

# Other Features
## Navigation Bar
* Shows logo and redirects the user to the home page when the logo is clicked
* Shows an "Airpnp Your Place" button to redirect the logged-in users to the spot creation page
* Features a drop down menu, which allows new users to log in or sign up, and allows logged-in users to manage their spots and reviews and log out
## Log In Modal
* Logs user in with the provided username/email, and password
* Both fields are are validated on both frontend and backend
## Sign Up Modal
* Sign user up with the provided email, username, first name, last name, and password
* All the fields are are validated on both frontend and backend

# Future Plan
## Account Management Page
* Allows logged-in user to set avatars, change personal information including email and password
## Login Modal
* Shows a "Forget Password" button to allow users reset their password
## Navigation Bar
* Shows user avatar on the dropdown menu button
* Shows more options in the dropdown menu to allow logged-in users to manage their trips and reservations
* Shows a search box to search spots in specific country/state/city or with specific keyword in name/description
* Shows a floating filter button which allows user to filter/order the spots by price, latitude, longitude, popularity, and/or rating
## Spot Detail Page
* Allows user to reserve the spot by providing the check-in and check-out dates through 2 input box and an interactive range picker calendar
* Shows total cost of the stay after the check-in and check-out dates selection
* Shows host name card with average rating and total spots owned
## Trip Management Page
* Shows all the reservations made by the current user with spot location, spot name, host information, and stay period
* Allows user to cancel or change an upcoming reservation
## Reservation Management Page
* Shows all the reservations for the spots owned by the current user with spot location, spot name, information of the user who made the reservation and stay period
* Allows user to cancel an upcoming reservation
