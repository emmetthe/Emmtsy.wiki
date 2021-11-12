```
{
    entities: {
        user: {
            1: {
              id: 1,
              username: "bob",
              email: "bob123@gmail.com", 
            },
        },
        category: {
            3: {
              id: 3,
              category_name: "Accessories",
            },
            10: {
              id: 10,
              category_name: "Clothing",
            },
        },
        product: {
            1: {
              id: 1,
              description: "very nice",
              product_name: "chair",
              seller_id: 1,
              category_id: 3,
              price: 15.00
            },
            30: {
              id: 16,
              description: "very small mouse",
              product_name: "mouse",
              seller_id: 18,
              category_id: 3,
              price: 5.00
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
            login: ["Incorrect username or password. Please try again."],
            cart_items: ["Your cart is currently empty!"],
        },
        session: { currentUserId: 14 }
    }
}