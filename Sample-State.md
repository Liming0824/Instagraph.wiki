    {
      entities:{
        users: {
            1: {
              id: 1,
              user_url: 'https://instagraph.com/username1/page',
              username: 'lastname_firstname',
              posts: [1,2],
              follows: [2],
              likes: [4]
              comments: [2],
              shares: [1],
              receives: []

            }
            2: {
              id: 2,
              user_url: 'https://instagraph.com/username2/page',
              username: 'lastname_firstname',
              posts: [3,4],
              follows: [1],
              likes: [1,3],
              comments: [1,3],
              shares: [],
              receives: [1]
            }
        }
        posts: {
            1: {
              id: 1,
              user_id: 2,
              body: 'this is my first post messages',
              post_imgs: [],
              comments: [],
              shares: []
            }
            2: {
              id: 2,
              user_id: 1,
              body: 'ok this is the second',
              post_imgs: [1,2],
              comments: [],
              shares: []
            }
            3: {
              id: 3,
              user_id: 2,
              body: 'I am getting my third post',
              post_imgs: [3,4,5],
              comments: [],
              shares: []
            }
            4: {
              id: 4,
              user_id: 2,
              body: 'For now, this is the last.',
              post_imgs: [6],
              comments: [1,2,3],
              shares: [1]
            }
        }
        post_imgs: {
            1: {
              id: 1,
              post_id: 2,
              img_url: '/imageurl/puppy'
            }
            2: {
              id: 2,
              post_id: 2,
              img_url: '/imageurl/cat'
            }
            3: {
              id: 3,
              post_id: 3,
              img_url: '/imageurl/kitty'
            }
            4: {
              id: 4,
              post_id: 3,
              img_url: '/imageurl/birds'
            }
            5: {
              id: 5,
              post_id: 3,
              img_url: '/imageurl/puppy'
            }
            6: {
              id: 6,
              post_id: 4,
              img_url: '/imageurl/cats'
            }
        }
        follows: {
            1: {
              id: 1,
              follower_id: 2,
              followee_id: 1
            }
            2: {
              id: 2,
              follower_id: 1,
              followee_id: 2
            }
        }
        likes: {
            1: {
              id: 1,
              post_id: 3,
              liker_id: 2
            }
            2: {
              id: 2,
              post_id: 4,
              liker_id: 1
            }
            3: {
              id: 3,
              post_id: 1,
              liker_id: 2
            }
        }
        comments: {
            1: {
              id: 1,
              body: 'this is a good post',
              post_id: 4,
              author_id: 2,
              parent_comment_id: null,
              children_comment: [2]
            }
            2: {
              id: 2,
              body: 'you are right',
              post_id: 4,
              author_id: 1,
              parent_comment_id: 1,
              children_comment: [3]
            }
            3: {
              id: 3,
              body: 'agree !',
              post_id: 4,
              author_id: 2,
              parent_comment_id: 2,
              children_comment: []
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
