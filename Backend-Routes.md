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

* POST /api/likes- like a video
* DELETE /api/likes - unlike a video

## **comments**

* POST /api/comments - comment on a video
* DELETE /api/comments - remove comment on a video

## **subscriptions**

* POST /api/subscriptions - subscribe to a channel
* DELETE /api/subscriptions - unsubscribe from a channel



