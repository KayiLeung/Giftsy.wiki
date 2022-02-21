```
{
    entity {
        users: {
            1: {
                id: 1,
                    email: "user1@test.com",
                        fname: "Alvin",
                            products: [1, 3, 4]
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
                    name: "Classic Silver Plated Picture Frame",
                    description: "Bright and bold with clean square corners this classic silver plated picture frame is a simple but stylish addition to any room.",
                        price: $19.99,
                            quantity: 2,
                                materials: "N/A",
                                    category: "Classic",
                                        sellerId: 2,
                                            rating: {
                    1: {
                        buyer_id: 1,
                            rating: 5
                    },
                    2: {
                        buyer_id: 2,
                            rating: 4
                    }
                }
            },

            2: {
                id: 2,
                    name: "Dad Mug - Christmas Gifts for Dad",
                    description: "Dad Mug - Christmas Gifts for Dad from Daughter or Son - Fathers Day Mug - Dad Gifts",
                            price: $19.99,
                                quantity: 2,
                                    details: "ceramic",
                                        category: "Holiday",
                                            sellerId: 1,
                                                rating: {
                    1: {
                        buyer_id: 20,
                            rating: 5,
                    },
                    2: {
                        buyer_id: 31,
                            rating: 4,
                    }
                }
            },

        },

        shopping_cart: {
            cart:{
                1. {
                    buyer_id: 1 {
                        product_id: 1
                            
                        product_id: 2
                    }
                    date_of_purchase: 02/10/2022             
                },
            

                2. {
                    buyer_id: 2 {
                        product_id: 1

                        product_id: 2
                    }
                    date_of_purchase: 02 / 19 / 2022
                }
            }    

        }

        ui: {
            modalOpen: true / false
        },

        errors: {
            login: ["Incorrect username/password combination"]
        },

        session: { currentUserSessionToken: sessionToken }
    }