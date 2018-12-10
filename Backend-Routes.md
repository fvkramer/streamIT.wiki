# **HTML**

***
* GET /   StaticPagesController#root

# **API Endpoints**

***

## **users**
* GET /api/users - returns videos each user uploaded
* POST /api/users - signs up a user

## **session**
* POST /api/session - log in
* DELETE /api/session - log out

## **videos**
* GET /api/videos - returns all videos
* GET /api/video/:id - returns video
* POST /api/videos - creates video
* PATCH /api/videos/:id - updates video
* DELETE /api/videos/:id - deletes video

## **channels**
* GET /api/channels - returns all channels
* GET /api/channel/:id/videos - returns all videos for a channel
* GET /api/channel/:id - returns channel info for given wildcard
* POST /api/channels - creates new channel
* PATCH /api/channels/:id - updates channel
* DELETE /api/channels/:id - removes a channel

## **likes**

* POST /api/videos/:id/likes - like a video
* DELETE /api/videos/:id/likes - unlike a video

## **comments**

* POST /api/videos/:id/comments - comment on a video
* DELETE /api/videos/:id/comments - remove comment on a video

## **subscriptions**

* POST /api/channels/:id/subscriptions - subscribe to a channel
* DELETE /api/channels/:id/subscriptions - unsubscribe from a channel



