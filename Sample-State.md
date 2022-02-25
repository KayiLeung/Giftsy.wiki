```
{
    entities: {
        users: {
            1: {
                id: 1,
                email: "user1@test.com",
                fname: "Alvin",
                lname: "Edward",
                products: [1, 3, 4],
            },

            2: {
                id: 2,
                email: "user2@test.com",
                fname: "Amy",
                products: [5, 7, 8]
            },
        },

        products: {
            1: {
                id: 1,
                title: "Classic Silver Plated Picture Frame",
                description: "Bright and bold with clean square corners this classic silver plated picture frame is a simple but stylish addition to any room.",
                quantity: 2,
                price: $19.99,
                sellerId: 2,
            },

            2: {
                id: 2,
                title: "Dad Mug - Christmas Gifts for Dad",
                description: "Dad Mug - Christmas Gifts for Dad from Daughter or Son - Fathers Day Mug - Dad Gifts",
                price: $19.99,
                quantity: 2,
                details: "ceramic",
                category: "Holiday",
                sellerId: 10,
            },

        },
        
        orders: {
            1: {
                id:1,
                buyer_id: 2,
                seller_id: 6,
                created_at: 2022/2/22
            },
            2: {
                id: 2,
                buyer_id: 20,
                seller_id: 16,
                created_at: 2022 / 2 / 22
            }

        }



        rating:{
            1: {
                id: 1,
                socre: 5,
                buyer_id: 10,
                product_id: 5,
            },
            2: {
                id: 2,
                socre: 4,
                buyer_id: 8,
                product_id: 5,
            }

        }

        categories:{
            1: {
                id: 1,
                category: 'classic',
                product_id: 19,
            }

            2: {
                id: 1,
                category: 'fun',
                product_id: 15,
            }
        }
    }
    

    ui: {
        modalOpen: true / false
    },

    errors: {
        usersError: ["Incorrect username/password combination"],
        sessionErrors: ['Plese login!'],
        listingErrors: ['Listing is not complete!']
    },

    session: {
         currentUserSessionToken: sessionToken 
    }
}
