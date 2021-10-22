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
                },
                3: {
                    id: 3,
                    email: 'yuzu@yuzu.org',
                    name: 'Yuzu'
                }
            },
            items: {
                1: {
                    id: 1,
                    sellerId: 3,
                    title: 'im yuzu'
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
            favorites: {
                1: {
                    id: 1,
                    likerId: 1,
                    itemId: 1,
                },
                2: {
                    id: 2,
                    likerId: 2,
                    itemId: 1,
                }
            }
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