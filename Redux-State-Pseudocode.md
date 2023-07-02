```JavaScript
store = {
  session: {
    user: {
      id,
      firstName,
      lastName,
      email,
      username
    }
  }
  spot: {
    spotList: {
      id: {
        spot,
        ownderId,
        address,
        city,
        state,
        country,
        lat,
        lng,
        name,
        description,
        price,
        createdAt,
        updatedAt,
        avgRating,
        previewImage,
        // properties below are only loaded when clicked into spot detail page
        spotImages: { 
          id,
          url,
          preview
        }
    },
}
```