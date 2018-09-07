My components are organized as follows:
* `Root`
    * `Instagraph App`
        * NavBar (always on the top)
        * main post component
        * FootBar
The following routes, defined in `Instagraph App`, will render components below the NavBar
* `/`
    * `Instagraph` -main page with link to login 
    * `sessionForm` component
    * `commentIndex` -component for all comments
    * `commentForm` -component for creating comment
    * `shares` -component for share to friend
    * `stories` -component for all following users new store
* `/explore` -explore button
    * `notice` component
* `/explore/people/suggested` -explore all suggested people
* `/signup`
    * `sessionForm`
* `/username` - user home page
    * `searchbar` - component
* `/accounts/edit` - user profile page
    * `userform` component 
* `/accounts/password/change` - user account password change
* `/username/following` - user following users list 
* `/username/follower` -user follower users list