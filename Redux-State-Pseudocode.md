```JavaScript
store = {
  maps: {
    geocode: {
      address_components: [
        {
          long_name: string,
          short_name: string,
          types: [
            strings
          ]
        }
      ],
      address_types: [
        strings
      ],
      coord: {
        lat: number,
        lng: number
      }
    }
  },
  reviews: {
    [spotId
    ]: {
      [reviewId]: {
        id: number,
        userId: number,
        spotId: number,
        review: string,
        stars: number,
        createdAt: string,
        updatedAt: string,
        User: {
          id: number,
          firstName: string,
          lastName: string
        },
        ReviewImages: [
          {
            id: number,
            url: string
          }
        ]
      }
    }
  },
  session: {
    user: {
      id: number,
      firstName: string,
      lastName: string,
      email: string,
      username: string
    },
    spots: {
      [spotId]: {
        id: number,
        ownerId: number,
        address: string,
        city: string,
        state: string,
        country: string,
        name: string,
        description: string,
        lat: number,
        lng: number,
        price: number,
        avgRating: number,
        previewImage: string,
        createdAt: string,
        updatedAt: string
      }
    },
    reviews: {
      [reviewId]: {
        id: number,
        userId: number,
        spotId: number,
        review: string,
        stars: number,
        createdAt: string,
        updatedAt: string,
        User: {
          id: number,
          firstName: string,
          lastName: string
        },
        ReviewImages: [
          {
            id: number,
            url: string
          }
        ],
        Spot: {
          id: number,
          ownerId: number,
          address: string,
          city: string,
          state: string,
          country: string,
          name: string,
          lat: number,
          lng: number,
          price: number,
          previewImage: string,
        }
      }
    }
  },
  spots: {
    spotList: {
      [page]: {
        [spotId]: {
          id: number,
          ownerId: number,
          address: string,
          city: string,
          state: string,
          country: string,
          name: string,
          description: string,
          lat: number,
          lng: number,
          price: number,
          avgRating: number,
          previewImage: string,
          createdAt: string,
          updatedAt: string
        }
      }
    },
    singleSpot: {
      id: number,
      ownerId: number,
      address: string,
      city: string,
      state: string,
      country: string,
      name: string,
      description: string,
      lat: number,
      lng: number,
      price: number,
      avgRating: number,
      numReviews: number,
      createdAt: string,
      updatedAt: string,
      Owner: {
        id: number,
        firstName: string,
        lastName: string
      },
      SpotImages: [
        {
          id: number,
          url: string,
          preview: boolean
        }
      ]
    }
  }
}
```