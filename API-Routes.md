## Users
_Unregistered users can signup for account_

* `POST /signup`

_Registered users can login_

* `POST /login`

_Users can view profiles_

* `GET /users/:userId`

***

## Photos
_Users can create, read, edit and delete photos_

_Getting all photos_

* `GET /photos`

_Create a photo_

* `POST /photos`

_Get one photo_

* `GET /photos/:photoId`

_Update specific photo_

* `PUT /photos/:photoId`

_Delete specific photo_

* `DELETE /photos/:photoId`

***

## Albums
_Users can create, read, edit and delete albums_

_Getting all albums_

* `GET /albums`

_Create an album_

* `POST /albums`

_Get one album_

* `GET /albums/:albumId`

_Update specific album_

* `PUT /albums/:albumId`

_Delete specific album_

* `DELETE /albums/:albumId`


***

## Comments
_Users can create, read, and delete comments_

_Getting all comments_

* `GET /photos/:photoId`

_Create a comment_

* `POST /photos/:photoId`


_Delete specific comment_

* `DELETE /comments/:commentId`


***
## Tags
_Users can create, read, and delete tags_

_Getting all tags_

* `GET /tags`

_Create a tag_

* `POST /tags`

_Delete specific tag_
* `DELETE /tags/:tagId`