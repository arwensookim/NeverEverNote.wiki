{
    entities: {
        user:{
            1: {
                id: 1,
                username: 'woody',
            },
            2: {
                id: 2,
                username: 'buzzlight'
            }
        },
        notes:{
            1: {
                id: 1,
                title: 'my catchphrase',
                body: 'To infinity and beyond!',
                user_id: 2,
                notebook_id: 4
            },
            2: {
                id: 2,
                title: 'snake',
                body: "there's a snake in my boot!",
                user_id: 1,
                notebook_id: 1
            },
            3: {
                id: 3,
                title: 'favorite',
                body: "You're my favorite deputy.",
                user_id: 1,
                notebook_id: 1
            },
            4: {
                id: 4,
                title: 'saved',
                body: "Woody once risked his life to save me. I couldn't call myself his friend if I weren't willing to do the same.",
                user_id: 2,
                notebook_id: 5
            },
            5: {
                id: 5,
                title: 'I am real',
                body: "So, who's the realy Buzz?",
                user_id: 1,
                notebook_id: 2
            },
            6: {
                id: 6,
                title: 'music',
                body: "Quiet, musical hog!",
                user_id: 2, 
                notebook_id: 6
            }
        },
        notebooks:{
            1: {
                id: 1,
                title: "Woody's quote",
                userId: 1
            },
            2: {
                id: 2,
                title: "Buzz's quote",
                userId: 2
            }
        },
        tags:{
            1: {
                id: 1,
                title: 'toystory 1'       
            },
            2: {
                id: 2,
                title: 'toystory 2'  
            },
            3: {
                id: 3,
                title: 'toystory 3'  
            }
        }
    }
}