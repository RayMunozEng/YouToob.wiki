# Frontend Routes
Our components are organized as follows:
* `Root`
  * `App`
    * `NavBar`
    * (main component goes here)
    * `Footer`
 
The following routes, defined in App, will render components between NavBar and Footer.
* `/`
  * `VideoIndex`
    * `VideoIndexItem`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/feed`
  * `VideoIndex`
  * `VideoIndexItem`
* `/users/:userId`
  * `ProfileComponent`
  * `VideoIndex`
    * `VideoIndexItem`
* `/videos/new`
  * `VideoForm`
* `/videos/:videoId`
  * `VideoShow`
  * `CommentIndex`
    * `CommentForm`
    * `CommentIndexItem`
* `/videos/:videoId/edit`
  * `VideoForm`
