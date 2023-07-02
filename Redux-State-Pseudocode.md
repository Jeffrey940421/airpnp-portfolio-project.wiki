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
    spots: set(id),
    reviews: set(id),
  },
  spot: {
    id: {
      id,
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
      avgRating,
      previewImage,
      createdAt,
      updatedAt,
      reviews: set(id),
      SpotImages: {
        id: {
          id,
          url,
          preview
        }
      }
      Owner: {
        id,
        firstName,
        lastName
      }     
    },
  },
  reviews: {
    id: {
      id,
      userId,
      spotId,
      review,
      stars,
      createdAt,
      updatedAt,
      User: {
        id,
        firstName,
        lastName
      }
      ReviewImages: {
        id: {
          id,
          url
        }
      }
    }
  }
}
```