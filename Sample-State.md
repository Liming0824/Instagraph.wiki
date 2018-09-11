    {
      entities:{
        users: {
            1: {
              id: 1,
              user_url: 'https://instagraph.com/username1/page',
              username: 'lastname_firstname',
              post_ids: [1,2],
              follow_ids: [2],
              comment_ids: [2]
            }
            2: {
              id: 2,
              user_url: 'https://instagraph.com/username2/page',
              username: 'lastname_firstname',
              post_ids: [3,4],
              follow_ids: [1],
              comment_ids: [1,3]
            }
        }
        posts: {
            1: {
              id: 1,
              user_id: 2,
              body: 'this is my first post messages',
              img_url: 'image_url/gfjkenifslgjifu',
              comment_ids: [],
              like_ids: [4],
              share_ids: []
            }
            2: {
              id: 2,
              user_id: 1,
              body: 'ok this is the second',
              img_url: 'image_url/gfjkenifslgjifu',
              comment_ids: [],
              like_ids: [4],
              share_ids: []
            }
            3: {
              id: 3,
              user_id: 2,
              body: 'I am getting my third post',
              img_url: 'image_url/gfjkenifslgjifu',
              comment_ids: [],
              like_ids: [4],
              share_ids: []
            }
            4: {
              id: 4,
              user_id: 2,
              body: 'For now, this is the last.',
              img_url: 'image_url/gfjkenifslgjifu',
              comment_ids: [1,2,3],
              like_ids: [4],
              share_ids: [1]
            }
        }

        comments: {
            1: {
              id: 1,
              body: 'this is a good post',
              post_id: 4,
              author_id: 2,
              parent_comment_id: null,
              children_comment_ids: [2],
              noticed: true
            }
            2: {
              id: 2,
              body: 'you are right',
              post_id: 4,
              author_id: 1,
              parent_comment_id: 1,
              children_comment_ids: [3],
              noticed: true
            }
            3: {
              id: 3,
              body: 'agree !',
              post_id: 4,
              author_id: 2,
              parent_comment_id: 2,
              children_comment_ids: [],
              noticed: true
            }
        }

        shares: {
            1: {
              id: 1,
              user_id: 1,
              receiver_id: 2,
              post_id: 4,
              body_messages: 'this is a great post, take a look'
            }
        }
      }
        ui: {
          loading: true/false
        },
        errors: {
          login: ["Incorrect username/password combination"],
          PostForm: ["Message body cannot be blank"],

        },
        session: { currentUserId: 2 }
    }
