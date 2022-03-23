Our service address is `https://socialdistribution-t13.herokuapp.com/api/v1`

## Remote accessible endpoints
You can access these endpoints using the credentials we gave you

* [GET `/authors/`](#get-authors)
* [GET `/authors/{author_id}/`](#get-authorsauthor_id)
* [GET `/authors/{author_id}/posts/`](#get-authorsauthor_idposts)

### GET `/authors/`
```json
{
  "type": "authors",
  "items": [
    {
      "id": 1,
      "url": "https://socialdistribution-t13.herokuapp.com/api/v1/authors/1/",
      "type": "author",
      "displayName": "Armianto Sumitro",
      "github": "https://github.com/armiantos",
      "profileImage": "https://avatars.githubusercontent.com/u/43416725?v=4"
    }
  ]
}
```

### GET `/authors/{author_id}/`
```json
{
  "id": 1,
  "url": "https://socialdistribution-t13.herokuapp.com/api/v1/authors/1/",
  "type": "author",
  "displayName": "Armianto Sumitro",
  "github": "https://github.com/armiantos",
  "profileImage": "https://avatars.githubusercontent.com/u/43416725?v=4"
}
```

### GET `/authors/{author_id}/posts/`
```json
{
  "type": "posts",
  "items": [
    {
      "id": 2,
      "title": "Armi's image post",
      "description": "A nice view",
      "content": "Cool image",
      "author": {
        "id": 1,
        "url": "https://socialdistribution-t13.herokuapp.com/api/v1/authors/1/",
        "type": "author",
        "displayName": "Armianto Sumitro",
        "github": "https://github.com/armiantos",
        "profileImage": "https://avatars.githubusercontent.com/u/43416725?v=4"
      },
      "visibility": "PUBLIC",
      "unlisted": false,
      "url": "https://socialdistribution-t13.herokuapp.com/api/v1/authors/1/posts/2/",
      "type": "post",
      "contentType": "image/jpeg;base64",
      "published": "2022-03-21T19:57:35.357779Z",
      "categories": [
        "photo"
      ]
    },
    {
      "id": 1,
      "title": "Armi's first post",
      "description": "Armi's first post",
      "content": "This is so exciting!",
      "author": {
        "id": 1,
        "url": "https://socialdistribution-t13.herokuapp.com/api/v1/authors/1/",
        "type": "author",
        "displayName": "Armianto Sumitro",
        "github": "https://github.com/armiantos",
        "profileImage": "https://avatars.githubusercontent.com/u/43416725?v=4"
      },
      "visibility": "PUBLIC",
      "unlisted": false,
      "url": "https://socialdistribution-t13.herokuapp.com/api/v1/authors/1/posts/1/",
      "type": "post",
      "contentType": "text/plain",
      "published": "2022-03-21T19:56:44.329453Z",
      "categories": [
        "none"
      ]
    }
  ]
}
```

### GET `/authors/{author_id}/posts/{post_id}`
```json
{
    "id": 2,
    "title": "Armi's image post",
    "description": "A nice view",
    "content": "Cool image",
    "author": {
        "id": 1,
        "url": "https://socialdistribution-t13.herokuapp.com/api/v1/authors/1/",
        "type": "author",
        "displayName": "Armianto Sumitro",
        "github": "https://github.com/armiantos",
        "profileImage": "https://avatars.githubusercontent.com/u/43416725?v=4"
    },
    "visibility": "PUBLIC",
    "unlisted": false,
    "url": "https://socialdistribution-t13.herokuapp.com/api/v1/authors/1/posts/2/",
    "type": "post",
    "contentType": "image/jpeg;base64",
    "published": "2022-03-21T19:57:35.357779Z",
    "categories": [
        "photo"
    ]
}
```