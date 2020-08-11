```javascript

{
    entities: {
        users: {
            1: {
                id: 1,
                username: 'jaron',
                session_token: 'banana', 
            }, 
            1: {
                id: 1,
                username: 'fred',
                session_token: 'apple', 
            }
        }, 
        servers: {
            1: {
                id: 1, 
                server_name: 'gamers',
                owner_id: 1
            }, 
            2: {
                id: 2,
                server_name: 'chatters',
                owner_id: 2
        },
        user_servers: {
            1: {
                user_id: 1,
                server_id: 1
            },
            2: {
                user_id: 2,
                server_id: 2
            }
        },
        channels: {
            1: {
                id: 1,
                channel_name: 'gamer channel',
                server_id: 1
            },
            2: {
                id: 2,
                channel_name: 'chat channel',
                server_id: 2
            },
        },
    },
    session: {
        currentUser: 1
    },
    ui: {
        loading: true/false
    }, 
    errors: {
        sessionErrors: ['Invalid credentials']
    }
}