```js
{
  entities: {
    users: {
      1: {
      id: 1,
      username: 'John',
      email: 'john@gmail.com'
    }
    2: {
      id: 2,
      username: 'sam',
      emial: 'sam@gmail.com'
    }
  }
  products: {
    1: {
      id: 1,
      title: "side_table",
      details: `Sidetable with a shelf and a door, measurement 31.5" H x 17.32" W x15.75" D`,
      seller_id: 1,
      price: $100,
      image: "side_table.jpg"
    }
    2: {
      id: 2,
      title: "coffe_table",
      details: `Clay Alder Home Toston 36-inch Coffee Table with X-Base`,
      seller_id: 2,
      price: $120,
      image: "coffe_table.jpg"
    }
  }
  reviews: {
    1: {
      id: 1,
      author_id: 2,
      product_id: 1,
      review: "It’s not necessarily a high quality item but for the price, it’s definitely worth it",
      rating:  4
    }
    2: {
      id: 2,
      author_id: 1,
      product_id: 2,
      review: `Looks nice but material is not sturdy. The metal is hollow and flimsy.`
      rating: 1
    }
  }
  cart: {
    1: {
      id: 1,
      user_id: 2,
      product_id: 1,
      quantity: 1
    }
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