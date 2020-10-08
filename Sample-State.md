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
                channelId:25,
                creatorId: 16,
            },
        13: {
                channelId: 13,
                creatorId: 14,
            },
        125: {
                channelId: 125,
                creatorId: 25,
            }
        },
    videos: {
        1: {
            videoId: 1,
            name: 'Box Jumping Fail',
            videoUrl: '.../aws/video_box',
            authorId: 1
            },
        2: {
            videoId: 2,
            name: 'Doing things Nicely',
            videoUrl: '.../aws/suprise_cat',
            authorId: 1
            }
        },
     channels: {
        1: { 
            id: 1,
            name:'Imyt',
            image_url: 'www.images.com/lASDF123ZX'
            },
        2: {
            id: 13,
            name: 'SmCharles',
            image_url: 'www.images.com/l44522LAKSDF:::Z'
            }
        },
    messages: {
        1: {
            messageId: 1,
            userId: 14,
            receivedMessages: [1,3,5,10],
            sentMessages: [2,4,7,8,9]
            },
        2: {
            messageId: 2,
            userId: 3,
            receivedMessages: [1,3,5,10],
            sentMessages: [2,4,7,8,9]    
        }
  },
  ui: {
    darkMode: true
  },
  errors: {
    login: ["Incorrect username/password combination"],
    videos: ['Trouble fetching video'],
    channels: ['Channel does not exist!']
  },
  session: { currentUserId: 1 }
}