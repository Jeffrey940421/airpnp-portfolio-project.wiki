**1. The most challenging part in the project**
***

The endpoint for booking editing is the most challenging part in the project. The first challenge that I encountered was the date validation. I had to compare the current date, booking start date, and booking end date to make sure the date provided by the user is valid. However, date comparison in JavaScript is proved to be quite tricky. I took different factors including time difference and date format into account to make my validator more reliable. The second major hurdle I faced was the date updating. Numerous edge cases demanded careful consideration to prevent any potential bugs or conflicts. What if the booking is already completed? What if the booking is still ongoing? What if the booking is not yet started but with conflicting start and/or end dates. I defined the expected user input and error handler for all these scenarios and made my code robust.
  
**2. The code logic that I proud of the most**
***

In the endpoint for booking editing, I was required to check if the updated start and end dates conflict with existing bookings for the specific spot. To avoid expensive multiple queries, I designed this query logic to retrieve the booking that needs to be edited while getting all the bookings that are associated with the same spot.
```JavaScript
const booking = await Booking.findByPk(bookingId, {
  include: {
    model: Spot,
    include: Booking
  }
});
```

**3. The thing I did to make the code DRYer**
***

I made all the edge case checking functions express middlewares and moved them to a separate utils file. Most of these middlewares can be shared by multiple endpoints.

**4. The lessons learned from the project**
***

At first, I tried to add as many as database-level constraints and model-level validations when I build the database. But I soon realized that it was too time-consuming and unnecessary at that moment. My top priority should be building the skeleton for the server and make my code running. So I adjusted my plan and started to focus on the basic functions of the endpoints. After I completed all the endpoints, I then came back to improve my database, making it more robust. In this way, I was able to complete this challenging project on time and well. From this experience, I learned how to prioritize my tasks under a tight schedule


**5. The things that I would like to have done but didn't have the time to do**
***

I originally planed to add an additional edge case to the endpoint for review creation, which disallows the users who haven't stayed at the specific spot to leave a review. This edge case could be checked by including the Bookings table in the query and check if the current user has one or more completed bookings associate with the specific spot. 

**5. Feature that can be added to the project**
***

A possible feature that can be added would be the review reply, which allows the owner to reply to the review for his/her spot, either thanking a guest for liking the spot, or explain to a guest about his/her complaints. This feature can be accomplished by involving a new review reply table with attributes including review id, spot id, and reply and making it associate with the review and spot tables.

      
    
