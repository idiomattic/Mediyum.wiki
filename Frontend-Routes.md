## Frontend Routes

* ## `/`
  * `Hello` renders story previews and welcome information for guests.
  * `SessionForm`, `StoriesIndex`
***

* ## `/signin`
  * `SessionForm` redirects to user feed on successful sign-in or sign-up submission.
***

* ## `/feed`
  * `Feed` renders homepage for users with valid session.
  * `StoriesIndex`
***

* ## `/users/:userId`
  * `Profile` renders relevant information and stories of a specified user.
  * `StoriesIndex`
***

* ## `/stories/new`
  * `StoryForm` renders form for writing and publishing new story.
***

* ## `/stories/:storyId`
  * `StoryShow` renders full content for specific story. 
  * `CommentsIndex`, `ClapsIndex`
***

* ## `/stories/:storyId/edit`
  * `StoryForm` renders form for editing an existing story.
