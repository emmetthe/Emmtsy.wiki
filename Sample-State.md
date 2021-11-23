```javascript
{
    entities: {
        user: {
            1: {
              id: 1,
              username: "bob",
              email: "bob123@gmail.com", 
            },
        },
        product: {
            1: {
              id: 1,
              description: "a very nice chair made out of oak",
              product_name: "handmade wooden chair",
              seller_id: 1,
              category_id: 3,
              price: 15.00,
              category_name: "furniture"
            },
            30: {
              id: 16,
              description: "an 18in silver plated necklace with the name of your choice",
              product_name: "custom name necklace",
              seller_id: 18,
              category_id: 3,
              price: 5.00
              category_name: "Jewelry & Accessories"
            },
        },
        cart_item: {
            1: {
              id: 1,
              productId: 2,
              quantity: 1,
              user_id: 2
            },
            2: {
              id: 2,
              productId: 5,
              quantity: 2,
              user_id: 10
            },
        },
        review: {
            1: {
              id: 1,
              product_id: 2,
              reviewer_id: 1,
              description: "This product was good",
              rating: 5,
            },
            23: {
              id: 23,
              product_id: 4,
              reviewer_id: 1,
              description: "This item was opened when it arrived",
              rating: 1,
            },
        },
        ui: {
          loading: true/false,
          modal: true/false
        },
        errors: {
            session: ["Incorrect username or password. Please try again."],
            cart_items: ["Your cart is currently empty!"],
        },
        session: { currentUserId: 14 }
    }
}