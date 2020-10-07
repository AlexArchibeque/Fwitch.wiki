```js
{
  entities: {
    users: {
        1: {
                id: 1,
                username: 'wonkman'
            }
        },
    follows: {
        25: {
                channel_id:25,
                creator_id: 16,
            },
        13: {
                channel_id: 13,
                creator_id: 14,
            },
        125: {
                channel_id: 125,
                creator_id: 25,
            }
        },
    videos: {
        1: {
            video_id: 1,
            name: 'Box Jumping Fail',
            video_url: '.../aws/video_box',
            author_id: 1
            },
        2: {
            video_id: 2,
            name: 'Doing things Nicely',
            video_url: '.../aws/suprise_cat',
            author_id: 1
            }
        },
    privateChats: {
        1: {
            private_chat_id: 1,
            user_id: 14,
            messages: [1,3,5,18]
            },
        2: {
            private_chat_id: 2,
            user_id: 3,
            messages: [14,17,18]    
        }
  },
  ui: {
    dark_mode: true
  },
  errors: {
    login: ["Incorrect username/password combination"],
    videos: ['Trouble fetching video']
  },
  session: { currentUserId: 1 }
}