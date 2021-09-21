* `Root`
  * `App`
    * `NavBar`
      * `all other components`
* `/`
  * `Splash`
* `/login`
  * `SessionForm` 
* `/signup`
  * `SessionForm` 
* `/feed`
  * `LeftNavWidgets`
  * `RightNav`
    *`SponsorsBlock`
    * `ContactsWidgets`
  * `Newsfeed`
    * `PostIndex` 
      * `PostIndexItem` 
        * `CommentsIndex`
          *`CommentIndexItem`
* `/users/:userId`
  * `Profile` 
    * `Header`
    * `IntroBlock`
    * `PhotoIndex`
      * `PhotoIndexItem`
    * `FriendIndex`
      * `FriendIndexItem`
    * `NewPostBlock`
    * `PostIndex` 
      * `PostIndexItem` 
        * `CommentsIndex`
          *`CommentIndexItem`
* `/users/:userId/edit`
  * `EditProfileForm`
* `/posts/new`
  * `PostForm`
* `/posts/:postId/edit`
  * `PostForm`