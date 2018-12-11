```js
{
  entities: {
    users: {
      1: {
      id: 1,
      username: 'John',
      email: 'john@gmail.com'
    },
    2: {
      id: 2,
      username: 'sam',
      emial: 'sam@gmail.com'
    }
  },
  products: {
    1: {
      id: 1,
      title: "Flower Girl Dresses",
      description: "Gorgeous ivory special occasion dress is perfect for flower girls and other formal events! A gorgeous and soft antiqued ivory colored lace is layered on top of a slip for an elegant look",
      seller_id: 1,
      price: 10.00,
      img_url: "flower_girl.jpg"
    },
    2: {
      id: 2,
      title: "Handmade cloth rag doll, pink teal fabric blonde doll, personalized doll, heirloom gift for girl, nursery decor, doll Mia",
      description: "This awesome heirloom doll is perfect for any kind of celebration, she is the life of the party! Her colors combination is sure to brighten a little girl's eyes!",
      seller_id: 2,
      price: 23.34,
      img_url: "doll.jpg"
    }
  },
  reviews: {
    1: {
      id: 1,
      author_id: 2,
      product_id: 1,
      review: "Beautiful dress. Shipped and received fast! Thank you!",
      rating:  4
    },
    2: {
      id: 2,
      author_id: 1,
      product_id: 2,
      review: "The colors are exactly what i was looking for and appears to be well made."
      rating: 5
    }
  },
  cart: {
    1: {
      id: 1,
      user_id: 2,
      product_id: 1,
      quantity: 1
    },
    2: {
      id: 2,
      user_id: 1,
      product_id: 2,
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