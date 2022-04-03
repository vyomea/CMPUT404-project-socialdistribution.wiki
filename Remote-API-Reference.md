# Types

## `Author`

```
{
    "type": "author",
    "id": string,                 // URL of API endpoint for information about the author
    "url": string,                // URL of API endpoint for information about the author
    "host": string,               // URL of the server the author is on
    "github": string | null,      // URL of the author's GitHub profile
    "profileImage": string | null // URL of the author's profile image
}
```

## `Post`

```
{
    "type": "post",
    "title": string,                    // title of the post
    "id": string,                       // URL of the API endpoint for this post
    "source": string,                   // URL to the source of this post
    "origin": string,                   // URL to the origin of this post
    "description": string,              // description of the post
    "contentType": "text/markdown"      // type of the post content
                 | "text/plain"
                 | "application/base64"
                 | "image/png;base64",
                 | "image/jpeg;base64",
    "content": string,                  // content of the post
    "author": Author,                   // author of the post
    "categories": string[],             // categories of the post
    "count": number,                    // number of comments on the post
    "comments": string,                 // URL of API endpoint for post's comments
    "published": string,                // ISO 8601 timestamp of when the post was published
    "visiblity": "PUBLIC" | "FRIENDS",  // who the post is visible to
    "unlisted": boolean,                // whether this post should be shown in timeline
    "likeCount": number                 // number of likes on the post
}
```

## `Comment`

```
{
    "type": "comment",
    "id": string,                  // URL of the API endpoint for this comment
    "author": Author,              // the author of this comment
    "contentType": "text/markdown" // type of the comment content
                 | "text/plain"
    "comment": string,             // content of the comment
    "published": string,           // ISO 8601 timestamp of when the comment was published
    "likeCount": number            // number of likes on the comment
}
```

## `Like`

```
{
    "type": "Like",
    "author": Author, // the author that is making the like
    "object": string, // URL of the API endpoint to get the post or comment being liked
}
```

## `FollowRequest`

```
{
    "type": "Follow",
    "actor": Author   // the author that is requesting to follow another author
}
```

# Endpoints

All endpoints are prefixed by the URL:

https://website404.herokuapp.com/

Authentication is done using HTTP Basic authentication using your provided credentials.

## Authors

### GET `/authors`

Get a list of authors on this server.

#### Request

##### Query Parameters

| Name   | Type    | Default | Description                            |
| ------ | ------- | ------- | -------------------------------------- |
| `page` | integer | 1       | the index of the page, starting from 1 |
| `size` | integer | 10      | the number of items per page           |

#### Response

##### Body

```
{
  "type": "authors",
  "items": Author[]  // a list of authors
}
```

##### Status Code

- **200** - successfully returned a list of authors

### GET `/authors/<author_id>`

Gets information about the author with ID `author_id`.

#### Request

##### URL

| Name        | Type | Default  | Description                                   |
| ----------- | ---- | -------- | --------------------------------------------- |
| `author_id` | UUID | required | the ID of the author to get information about |

#### Response

##### Body

```
Author // the request author
```

##### Status Code

- **200** - successfully returned the author
- **404** - author with that ID does not exist

### GET `/authors/<author_id>/followers`

Gets a list of authors who follow the author with ID `author_id`.

#### Request

##### Query Parameters

| Name        | Type | Default  | Description                                  |
| ----------- | ---- | -------- | -------------------------------------------- |
| `author_id` | UUID | required | the ID of the author to get the followers of |

#### Response

##### Body

```
{
    "type": "followers",
    "items": Author[]    // list of followers
}
```

##### Status Code

- **200** - successfully returned the list of followers
- **404** - author with that ID does not exist

### GET `/authors/<author_id>/followers/<follower_id>`

Check if the author with ID `follower_id` follows the author with ID `author_id`.

#### Request

##### URL

| Name          | Type   | Default  | Description                                         |
| ------------- | ------ | -------- | --------------------------------------------------- |
| `author_id`   | UUID   | required | the ID of the author to get the followers of        |
| `follower_id` | string | required | the ID of the author to check if they are following |

#### Response

##### Body

```
boolean // true if they are following, false otherwise
```

##### Status Code

- **200**: successfully returned following status
- **404**: the author with ID `author_id` does not exist, or the author with ID `follower_id` does not exist

## Posts

### GET `/authors/<author_id>/posts`

Get a list of recent posts by the author with ID `author_id`.

#### Request

##### URL

| Name        | Type | Default  | Description                              |
| ----------- | ---- | -------- | ---------------------------------------- |
| `author_id` | UUID | required | the ID of the author to get the posts of |

##### Query Parameters

| Name   | Type    | Default | Description                            |
| ------ | ------- | ------- | -------------------------------------- |
| `page` | integer | 1       | the index of the page, starting from 1 |
| `size` | integer | 10      | the number of items per page           |

#### Response

##### Body

```
{
    "type": "posts",
    "items": Post[]  // the list of requested posts
}
```

### GET `/authors/<author_id>/posts/<post_id>`

Get the post with ID `post_id` written by the author with ID `author_id`.

#### Request

##### URL

| Name        | Type | Default  | Description                      |
| ----------- | ---- | -------- | -------------------------------- |
| `author_id` | UUID | required | the ID of the author of the post |
| `post_id`   | UUID | required | the ID of the post               |

#### Response

##### Body

```
Post // information about the requested post
```

##### Status Code

- **200**: successfully returned information about the post
- **404**: the author or post was not found

### GET `/authors/<author_id>/posts/<post_id>/image`

Get the image, if it exists, of the post with ID `post_id` authored by the author with ID `author_id`. The returned value will itself be a `Post` which contains the base64-encoded image in its `content` field.

#### Request

##### URL

| Name        | Type | Default  | Description                      |
| ----------- | ---- | -------- | -------------------------------- |
| `author_id` | UUID | required | the ID of the author of the post |
| `post_id`   | UUID | required | the ID of the post               |

#### Response

##### Body

```
Post // the post containing the image
```

##### Status Code

- **200**: successfully returned the post with the image
- **404**: the author or the post with ID `post_id` do not exist, or that post does not have an image

## Comments

### GET `/authors/<author_id>/posts/<post_id>/comments`

Get a list of the comments on the post with `post_id` authored by the author with ID `author_id`.

#### Request

##### URL

| Name        | Type | Default  | Description                                             |
| ----------- | ---- | -------- | ------------------------------------------------------- |
| `author_id` | UUID | required | the ID of the author of the post to get the comments of |
| `post_id`   | UUID | required | the ID of the post to get the comments of               |

##### Query Parameters

| Name   | Type    | Default | Description                            |
| ------ | ------- | ------- | -------------------------------------- |
| `page` | integer | 1       | the index of the page, starting from 1 |
| `size` | integer | 10      | the number of items per page           |

#### Response

##### Body

```
{
    "type": "comments",
    "items": Comment[]  // the list of comments
}
```

##### Status Code

- **200**: successfully returned the list of comments
- **404**: the author or the post do not exist

### POST `/authors/<author_id>/posts/<post_id>/comments`

Post a comment on the post with `post_id` authored by the author with ID `author_id`.

Requires authentication.

#### Request

##### URL

| Name        | Type | Default  | Description                                             |
| ----------- | ---- | -------- | ------------------------------------------------------- |
| `author_id` | UUID | required | the ID of the author of the post to get the comments of |
| `post_id`   | UUID | required | the ID of the post to get the comments of               |

##### Body

```
{
    "comment": string,              // the content of the comment
    "contentType": "text/plain"     // the type of the comment content
                 | "text/markdown",
    "author": {
        "id": string                // the URL of the API endpoint for the comment author
    }
}
```

#### Response

##### Body
None.

##### Status Code

- **200**: successfully posted the comment
- **400**: the comment data is invalid
- **404**: the author or the post do not exist

### GET `/authors/<author_id>/posts/<post_id>/comments/<comment_id>`

Get information about the comment with ID `comment_id` on the post with ID `post_id` authored by the author with ID `author_id`.

#### Request

##### URL

| Name         | Type | Default  | Description                                             |
| ------------ | ---- | -------- | ------------------------------------------------------- |
| `author_id`  | UUID | required | the ID of the author of the post to get the comments of |
| `post_id`    | UUID | required | the ID of the post to get the comments of               |
| `comment_id` | UUID | required | the ID of the comment to get                            |

#### Response

##### Body

```
Comment // information about the requested comment
```

##### Status Code

- **200**: successfully returned information about the requested comment
- **404**: the author, post, or comment do not exist

## Likes

### GET `/authors/<author_id>/posts/<post_id>/likes`

Get a list of likes on the post with ID `post_id` authored by the author with ID `author_id`.

#### Request

##### URL

| Name        | Type | Default  | Description                                          |
| ----------- | ---- | -------- | ---------------------------------------------------- |
| `author_id` | UUID | required | the ID of the author of the post to get the likes of |
| `post_id`   | UUID | required | the ID of the post to get the likes of               |

#### Response

##### Body

```
{
    "type": "likes",
    "items": Like[]  // the list of likes
}
```

##### Status Code

- **200**: successfully returned the list of likes
- **404**: the author or post do not exist

### GET `/authors/<author_id>/posts/<post_id>/comments/<comment_id>/likes`

Get a list of likes on the comment with ID `comment_id` on the post with ID `post_id` authored by the author with ID `author_id`.

#### Request

##### URL

| Name         | Type          | Default                                   | Description                                        |
| ------------ | ------------- | ----------------------------------------- | -------------------------------------------------- |
| `author_id`  | UUID          | required                                  | the ID of the author of the post the comment is on |
| `post_id`    | UUID          | required                                  | the ID of the post the comment is on               |
| `comment_id` | UUID required | the ID of the comment to get the likes of |

#### Response

##### Body

```
{
    "type": "likes",
    "items": Like[]  // the list of likes
}
```

##### Status Code

- **200**: successfully returned the list of likes
- **404**: the author, post, or comment do not exist


### GET `/authors/<author_id>/liked`

Get a list of public posts and comments that the author with ID `author_id` liked.

#### Request

##### URL

| Name        | Type | Default  | Description                              |
| ----------- | ---- | -------- | ---------------------------------------- |
| `author_id` | UUID | required | the ID of the author to get the likes of |

#### Response

##### Body

```
{
    "type": "liked",
    "items": Like[] // the list of likes
}
```

##### Status Code

- **200**: successfully returned the list of likes
- **404**: the author with ID `author_id` does not exist

## Inbox

### POST `/authors/<author_id>/inbox`

Send a post, like, or follow request to the author with ID `author_id`.

Sending a post requires that the author you are sending the post to follows you.

Requires authentication.

#### Request

##### URL

| Name        | Type | Default  | Description                             |
| ----------- | ---- | -------- | --------------------------------------- |
| `author_id` | UUID | required | the ID of the author to send an item to |

##### Body
For a post:
```
{
    "type": "post",
    "id": string,     // URL of the API endpoint for this post
    "author": {
        "id": string  // URL of the API endpoint of the author of this post
    }
}
```

For a like:
```
{
    "type": "Like",
    "object": string, // URL of the API endpoint for the post or comment being liked
    "author": {
        "id": string  // URL of the API endpoint for the author liking the post
    }
}
```

For a follow request:
```
{
    "type": "Follow",
    "object": {
        "id": string  // URL of the API endpoint for the author that the author wants to follow
    },
    "actor": {
        "id": string  // URL of the API endpoint for the author making the request
    }
}
```

#### Response

##### Body

None.

##### Status Code

- **200**: the item was successfully sent
- **400**: there is a problem with the sent item
- **401**: not authenticated, or insufficient permissions to send the item
- **404**: the author or a referenced object in the item does not exist
