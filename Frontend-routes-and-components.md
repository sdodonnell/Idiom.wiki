Our components are organized as follows:

* `Root`
  * `App`
    * `Nav Bar`
    * ...other components
    * `Footer`

The following routes, defined in App, will render components between `NavBar` and `Footer`.

* `/`
  * `Splash`
    * `FeaturedStories`
      * `StoryIndexItem`
    * `StoryIndex`
      * `StoryIndexItem`
    * `Popular Stories`
      * `StoryIndexItem`
    * `ReadingList`
      * `StoryIndexItem`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/users/:userId`
  * `UserProfile`
     * `StoryIndex`
        * `StoryIndexItem`
* `/users/:userId/:storyId`
  * `StoryForm`
* `/stories/new`
  * `StoryForm`
* `/stories/:storyId`
  * `StoryComponent`
    * `CommentsIndex`
      * `CommentsIndexItem`