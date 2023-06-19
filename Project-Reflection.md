**1. The most challenging part in the project**
***

The endpoint for booking editing is the most challenging part in the project. The first challenge that I encountered was the date validation. I had to compare the current date, booking start date, and booking end date to make sure the date provided by the user is valid. However, date comparison in JavaScript is proved to be quite tricky. I took different factors including time difference and date format into account to make my validator more reliable. The second major hurdle I faced was the date updating. Numerous edge cases demanded careful consideration to prevent any potential bugs or conflicts. What if the booking is already completed? What if the booking is still ongoing? What if the booking is not yet started but with conflicting start and/or end dates. I defined the expected user input and error handler for all these scenarios and made my code robust.

**2. The code logic that I proud of the most**
***

In the endpoint for booking editing, I was required to check if the updated start and end dates conflict with existing bookings for the specific spot. To avoid expensive multiple queries, I designed this query logic to retrieve the booking that needs to be edited while getting all the bookings that are associated with the same spot.
`const booking = await Booking.findByPk(bookingId, {`
`  include: {`
`    model: Spot,`
`    include: Booking`
`  }`
`});`
***

      
    
