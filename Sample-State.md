```js

{
    entitites: {
        users: {
            5: {
                id: 5,
                username: 'person1',
                email: 'person@email.com',
            }
        },
        products: {
            2: {
                id: 2,
                sellerId: 5,
                name: 'The Catcher in the Rye',
                price: 13.49,
                description:
                    'The "brilliant, funny, meaningful novel" (The New Yorker) that established J. D. Salinger as a leading voice in American literature—and that has instilled in millions of readers around the world a lifelong love of books.\n"If you really want to hear about it, the first thing you\'ll probably want to know is where I was born, and what my lousy childhood was like, and how my parents were occupied and all before they had me, and all that David Copperfield kind of crap, but I don\'t feel like going into it, if you want to know the truth."\nThe hero-narrator of The Catcher in the Rye is an ancient child of sixteen, a native New Yorker named Holden Caufield. Through circumstances that tend to preclude adult, secondhand description, he leaves his prep school in Pennsylvania and goes underground in New York City for three days.',
                category: 'Classics'
            }
        },
        cart_items: {
            1: {
                id: 1,
                user_id: 3,
                product_id: 7,
                quantity: 1
            }
        },
        wishlists: {
            2: {
                id: 2,
                user_id: 3,
                name: 'christmas gifts',
                description: 'what to get people for christmas'
            }
        },
        whishlist_items: {
            4: {
                id: 4,
                wishlist_id: 2,
                product_id: 19,
                in_cart: false
            }
        }
    },
    session: {
        currentUser: 3
    },
    ui: {
        modalOpen: true
    },
    errors: {
        userErrors: [],
        sessionErrors: [],
        postErrors: []
    }
}

```