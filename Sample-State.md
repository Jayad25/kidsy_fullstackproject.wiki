```js
{
  entities: {
    users: {
      1: {
      id: 1,
      userName: 'John',
      email: 'john@gmail.com'
    },
    2: {
      id: 2,
      userName: 'sam',
      email: 'sam@gmail.com'
    }
  },
  products: {
    1: {
      id: 1,
      title: "Flower Girl Dresses",
      description: "Gorgeous ivory special occasion dress is perfect for flower girls and other formal events! A gorgeous and soft antiqued ivory colored lace is layered on top of a slip for an elegant look",
      sellerId: 1,
      price: 10.00,
      imgUrl: "flower_girl.jpg"
    },
    2: {
      id: 2,
      title: "Handmade cloth rag doll, pink teal fabric blonde doll, personalized doll, heirloom gift for girl, nursery decor, doll Mia",
      description: "This awesome heirloom doll is perfect for any kind of celebration, she is the life of the party! Her colors combination is sure to brighten a little girl's eyes!",
      sellerId: 2,
      price: 23.34,
      imgUrl: "doll.jpg"
    }
  },
  reviews: {
    1: {
      id: 1,
      authorId: 2,
      productId: 1,
      review: "Beautiful dress. Shipped and received fast! Thank you!",
      rating:  4
    },
    2: {
      id: 2,
      authorId: 1,
      productId: 2,
      review: "The colors are exactly what i was looking for and appears to be well made."
      rating: 5
    }
  },
  cart: {
    1: {
      id: 1,
      userId: 2,
      productId: 1,
      quantity: 1
    },
    2: {
      id: 2,
      userId: 1,
      productId: 2,
      quantity: 1
    }
  }

  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
  },
  session: { currentUserId: 2 }
}
```