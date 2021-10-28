```javascript
    { 
        entities: {
            users: {
                1: {
                    id: 1,
                    email: 'notadog@odg.com',
                    name: 'Good Boy'
                },
                2: {
                    id: 2,
                    email: 'stationerylvr@paper.com',
                    name: 'Highlighter Smith'
                }
            },
            shops: {
                1: {
                    id: 1,
                    name: 'yuzuland',
                    description: 'i draw and stuff'
                }
            }
            items: {
                1: {
                    id: 1,
                    shopId: 1,
                    categoryId: 1
                    title: 'im yuzu',
                    description: 'self-portrait',
                    imageUrl: '/yuzu.png',
                    price: '99.99',
                    options: {
                        size: '20x20',
                        quantity: '5'
                    },
                    favorite: true,
                    fav_count: 20
                }
            },
            reviews: {
                1: {
                    id: 1,
                    reviewerId: 2,
                    itemId: 1,
                    content: 'wow it's so beautiful!!! amazing piece of work'
                },
                2: {
                    id: 2,
                    reviewerId: 1,
                    itemId: 1,
                    content: 'do u take commissions? i want to hang more prints on my wall'
                }
            },
            carts: {
                1: {
                    id: 1,
                    userId: 1
                },
                2: {
                    id: 2,
                    userId: 2
                }
            },
            categories: {
                1: {
                    id: 1,
                    itemId: 1,
                    title: 'fruit',
                    description: 'images of seasonal fruits'
                }
            },
        },
        ui: {
            modal: true/false,
            pagination: true/false,
            sorting: true/false
        },
        errors: {
            login: ['Incorrect username or password.'],
            reviewForm: ['Review cannot be blank']
        },
        session: { currentUserId: 2 }
    }
```