Our service address is `https://socialdistribution-t13.herokuapp.com/api/v1`

## Table of contents
* [Remote accessible endpoints](#remote-accessible-endpoints)
* [Local accessible endpoints](#local-accessible-endpoints)

## Remote accessible endpoints
You can access these endpoints using the credentials we gave you

* [GET `/authors/`](#get-authors)
* [GET `/authors/{author_id}/`](#get-authorsauthor_id)
* [GET `/authors/{author_id}/liked`](#get-authorsauthor_idliked)
* [GET `/authors/{author_id}/posts/`](#get-authorsauthor_idposts)
* [GET `/authors/{author_id}/posts/{post_id}`](#get-authorsauthor_idpostspost_id)
* [GET `/authors/{author_id}/posts/{post_id}/image`](#get-authorsauthor_idpostspost_idimage)
* [GET `/authors/{author_id}/posts/{post_id}/likes`](#get-authorsauthor_idpostspost_idlikes)
* [GET `/authors/{author_id}/posts/{post_id}/likes/{like_author_id}`](#get-authorsauthor_idpostspost_idlikeslike_author_id)
* [GET `/authors/{author_id}/posts/{post_id}/comments/`](#get-authorsauthor_idpostspost_idcomments)
* [GET `/authors/{author_id}/posts/{post_id}/comments/{comment_id}`](#get-authorsauthor_idpostspost_idcommentscomment_id)
* [POST `/authors/{AUTHOR_ID}/inbox/`](#post-authorsauthor_idinbox)
  * [Send a `post` object to `author_id`](#send-a-post-object-to-author_id)
  * [Send a `like` object to `author_id`](#send-a-like-object-to-author_id)
  * [Send a `comment` object to `author_id`](#send-a-comment-object-to-author_id)
  * [Send a `follow` object to `author_id`](#send-a-follow-object-to-author_id)
* [GET `/authors/{author_id}/followers/`](#get-authorsauthor_idfollowers)
* [GET `/authors/{author_id}/followers/{follower_author_id}`](#get-authorsauthor_idfollowersfollower_author_id)
* [PUT `/authors/{author_id}/followers/{follower_author_id}`](#put-authorsauthor_idfollowersfollower_author_id)
* [DELETE `/authors/{author_id}/followers/{follower_author_id}`](#delete-authorsauthor_idfollowersfollower_author_id)

### GET `/authors/`
| Success |
| --- |
| 200 |
| List of authors on the server |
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
| Success | Not Found | 
| --- | --- | 
| 200 | 404 |
| The author with an id of `{author_id}` | No author with the id of `{author_id}` exists on the server |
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



### GET `/authors/{author_id}/liked`

| Success | Not Found | 
| --- | --- | 
| 200 | 404 |
| A list of liked items by author with id `{author_id}` | No author with the id of `{author_id}` exists on the server |
```json
{
  "type": "liked",
  "items": [
    {
      "author": {
        "url": "http://socialdistribution-t13.herokuapp.com/api/v1/authors/47",
        "type": "author",
        "displayName": "Armianto Sumitro2",
        "github": "https://github.com/armiantos",
        "profileImage": "https://avatars.githubusercontent.com/u/43416725?v=4",
        "id": "http://socialdistribution-t13.herokuapp.com/api/v1/authors/47"
      },
      "type": "Like",
      "summary": "Armianto Sumitro2 likes your post",
      "object": "http://socialdistribution-t13.herokuapp.com/api/v1/authors/3/posts/11"
    }
  ]
}
```


### GET `/authors/{author_id}/posts/`
| Success | Not Found | 
| --- | --- | 
| 200 | 404 |
| A list of posts by author with id `{author_id}` | No author with the id of `{author_id}` exists on the server |
```json
{
  "title": "Skyrim: Markdown Edition",
  "description": "I used to be a web developer like you...",
  "content": "### I Love Skyrim\r\nHere's a list of my favourite Skyrim quotes: \r\n- Iron Sword Huh? What Are You Killing? Butterflies?\r\n- Wait... I Know You...\r\n- Psst! Hey. I know who you are. Hail Sithis!\r\n- Never Should've Come Here!\r\n- Those Warriors From Hammerfell? They've Got Curved Swords. Curved. Swords.\r\n- I Used To Be An Adventurer Like You, Then I Took An Arrow In The Knee",
  "author": {
    "url": "http://socialdistribution-t13.herokuapp.com/api/v1/authors/13",
    "type": "author",
    "displayName": "Todd Howard",
    "github": "https://github.com/Todd-Howard",
    "profileImage": "https://static.miraheze.org/thefinalrumblewiki/7/74/Tohdh.jpg",
    "id": "http://socialdistribution-t13.herokuapp.com/api/v1/authors/13"
  },
  "visibility": "PUBLIC",
  "unlisted": false,
  "source": "http://socialdistribution-t13.herokuapp.com/api/v1/authors/13/posts/14",
  "type": "post",
  "contentType": "text/markdown",
  "published": "2022-04-04T05:13:18.877007Z",
  "categories": [
    "skyrim"
  ],
  "origin": "http://socialdistribution-t13.herokuapp.com/api/v1/authors/13/posts/14",
  "count": 0,
  "commentsSrc": {
    "type": "comments",
    "page": 1,
    "post": "http://socialdistribution-t13.herokuapp.com/api/v1/authors/13/posts/14",
    "id": "http://socialdistribution-t13.herokuapp.com/api/v1/authors/13/posts/14/comments",
    "comments": []
  },
  "id": "http://socialdistribution-t13.herokuapp.com/api/v1/authors/13/posts/14"
}
```
### GET `/authors/{author_id}/posts/{post_id}`
| Success | Not Found | 
| --- | --- | 
| 200 | 404 |
| The post of `{post_id}` by author with id `{author_id}` | No author with the id of `{author_id}` exists on the server, or post of id {post_id} is not by the author with id of `{author_id}` |
```json
{
  "title": "This is a new post",
  "description": "This is a description of a post",
  "content": "This is my first post!",
  "author": {
    "url": "http://socialdistribution-t13.herokuapp.com/api/v1/authors/47",
    "type": "author",
    "displayName": "Armianto Sumitro2",
    "github": "https://github.com/armiantos",
    "profileImage": "https://avatars.githubusercontent.com/u/43416725?v=4",
    "id": "http://socialdistribution-t13.herokuapp.com/api/v1/authors/47"
  },
  "visibility": "PUBLIC",
  "unlisted": false,
  "source": "http://socialdistribution-t13.herokuapp.com/api/v1/authors/47/posts/13",
  "type": "post",
  "contentType": "text/plain",
  "published": "2022-04-04T03:46:12.958376Z",
  "categories": [
    "new"
  ],
  "origin": "http://socialdistribution-t13.herokuapp.com/api/v1/authors/47/posts/13",
  "count": 1,
  "commentsSrc": {
    "type": "comments",
    "page": 1,
    "post": "http://socialdistribution-t13.herokuapp.com/api/v1/authors/47/posts/13",
    "id": "http://socialdistribution-t13.herokuapp.com/api/v1/authors/47/posts/13/comments",
    "comments": [
      {
        "id": "http://socialdistribution-t13.herokuapp.com/api/v1/authors/13/posts/13/comments/4",
        "author": {
          "url": "http://socialdistribution-t13.herokuapp.com/api/v1/authors/13",
          "type": "author",
          "displayName": "Todd Howard",
          "github": "https://github.com/Todd-Howard",
          "profileImage": "https://static.miraheze.org/thefinalrumblewiki/7/74/Tohdh.jpg",
          "id": "http://socialdistribution-t13.herokuapp.com/api/v1/authors/13"
        },
        "comment": "I love skyrim",
        "type": "comment",
        "contentType": "text/plain",
        "published": "2022-04-04T03:46:22.580676Z"
      }
    ]
  },
  "id": "http://socialdistribution-t13.herokuapp.com/api/v1/authors/47/posts/13"
}
```

### GET `/authors/{author_id}/posts/{post_id}/image`
| Success | Not Found | 
| --- | --- | 
| 200 | 404 |
| The base64 encoding of the image associated with `{post_id}` by author with id `{author_id}` | No author with the id of `{author_id}` exists on the server, or post of id {post_id} is not by the author with id of `{author_id}`, or the post is not an image |

Returns the base 64 encoding of the post's image if it has one, otherwise returns a 404 status code. The response's content type will be `image/png;base64` or `image/jpeg;base64`. The content type and response data can then be used in an image source as follows:
```html
<img src='data:{{ content-type }}, {{ data }}'/>
```
For example: 
```html
<img src='data:image/jpeg;base64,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>
```

### GET `/authors/{author_id}/posts/{post_id}/likes`

| Success | Not Found | 
| --- | --- | 
| 200 | 404 |
| The list of likes on the post of `{post_id}` by author with id `{author_id}` | No author with the id of `{author_id}` exists on the server, or post of id {post_id} is not by the author with id of `{author_id}` |

```json
{
    "type": "likes",
    "items": [
        {
            "author": {
                "id": 4,
                "url": "http://localhost:8000/api/v1/authors/4",
                "type": "author",
                "displayName": "Tom Brady",
                "github": "https://github.com/tb12",
                "profileImage": "https://static.www.nfl.com/image/private/t_headshot_desktop/league/n7fj5fjblf6pdgjdtphr"
            },
            "type": "Like",
            "summary": "Tom Brady likes your post",
            "object": "http://localhost:8000/api/v1/authors/1/posts/28"
        },
        {
            "author": {
                "id": 3,
                "url": "http://localhost:8000/api/v1/authors/3",
                "type": "author",
                "displayName": "Aaron Rodgers",
                "github": "https://github.com/aaron-rodgers",
                "profileImage": "https://static.www.nfl.com/image/private/t_headshot_desktop/league/hh8azxeqpydxofvo0suc"
            },
            "type": "Like",
            "summary": "Aaron Rodgers likes your post",
            "object": "http://localhost:8000/api/v1/authors/1/posts/28"
        }
    ]
}
```

### GET `/authors/{author_id}/posts/{post_id}/likes/{like_author_id}`

| Success | Not Found | 
| --- | --- | 
| 200 | 404 |
| The like item by `{like_author_id}` on the post of `{post_id}` by author with id `{author_id}` | No author with the id of `{author_id}` exists on the server, or post of id {post_id} is not by the author with id of `{author_id}`, or author `{like_author_id}` did no like post `{post_id}` |

```json
 {
     "@context": "https://www.w3.org/ns/activitystreams",
     "summary": "Lara Croft Likes your post",         
     "type": "Like",
     "author":{
         "type":"author",
         "id":"http://127.0.0.1:5454/authors/9de17f29c12e8f97bcbbd34cc908f1baba40658e",
         "host":"http://127.0.0.1:5454/",
         "displayName":"Lara Croft",
         "url":"http://127.0.0.1:5454/authors/9de17f29c12e8f97bcbbd34cc908f1baba40658e",
         "github":"http://github.com/laracroft",
         "profileImage": "https://i.imgur.com/k7XVwpB.jpeg"
     },
     "object":"http://127.0.0.1:5454/authors/9de17f29c12e8f97bcbbd34cc908f1baba40658e/posts/764efa883dda1e11db47671c4a3bbd9e"
}
    
```


### GET `/authors/{author_id}/posts/{post_id}/comments/`

| Success | Not Found | 
| --- | --- | 
| 200 | 404 |
| A list of comments on the post of `{post_id}` by author with id `{author_id}` | No author with the id of `{author_id}` exists on the server, or post of id {post_id} is not by the author with id of `{author_id}` |

```json
{
  "type": "comments",
  "comments": [
    {
      "id": "http://socialdistribution-t13.herokuapp.com/api/v1/authors/47/posts/11/comments/3",
      "author": {
        "url": "http://socialdistribution-t13.herokuapp.com/api/v1/authors/47",
        "type": "author",
        "displayName": "Armianto Sumitro2",
        "github": "https://github.com/armiantos",
        "profileImage": "https://avatars.githubusercontent.com/u/43416725?v=4",
        "id": "http://socialdistribution-t13.herokuapp.com/api/v1/authors/47"
      },
      "comment": "This is so true!",
      "type": "comment",
      "contentType": "text/plain",
      "published": "2022-04-04T03:45:47.545111Z"
    }
  ]
}
```

### GET `/authors/{author_id}/posts/{post_id}/comments/{comment_id}`

| Success | Not Found | 
| --- | --- | 
| 200 | 404 |
| The comment with id `{comment_id}` on the post of `{post_id}` by author with id `{author_id}` | No author with the id of `{author_id}` exists on the server, or post of id {post_id} is not by the author with id of `{author_id}`, or there is no comment `{comment_id}` on post `{post_id}` |

```json
{
  "id": "http://socialdistribution-t13.herokuapp.com/api/v1/authors/47/posts/11/comments/3",
  "author": {
    "url": "http://socialdistribution-t13.herokuapp.com/api/v1/authors/47",
    "type": "author",
    "displayName": "Armianto Sumitro2",
    "github": "https://github.com/armiantos",
    "profileImage": "https://avatars.githubusercontent.com/u/43416725?v=4",
    "id": "http://socialdistribution-t13.herokuapp.com/api/v1/authors/47"
  },
  "comment": "This is so true!",
  "type": "comment",
  "contentType": "text/plain",
  "published": "2022-04-04T03:45:47.545111Z"
}
```

### POST `/authors/{author_id}/inbox/`

#### Send a `post` object to `author_id`
| Not Implemented | Not Found | 
| --- | --- | 
| 501 | 404 |
| - | No author with the id of `{author_id}` exists on the server |
```json
```

#### Send a `like` object to `author_id`
| Success | ? | Not Found | 
| --- | --- | --- | 
| 200 | 204 | 404 |
| A like object | ? | No author with the id of `{author_id}` exists on the server |

```json
{
  "type": "Like",
  "author": {
    "url": "http://socialdistribution-t13.herokuapp.com/api/v1/authors/13",
    "type": "author",
    "displayName": "Todd Howard",
    "github": "https://github.com/Todd-Howard",
    "profileImage": "https://static.miraheze.org/thefinalrumblewiki/7/74/Tohdh.jpg",
    "id": "http://socialdistribution-t13.herokuapp.com/api/v1/authors/13"
  },
  "object": "http://socialdistribution-t13.herokuapp.com/api/v1/authors/13/posts/14"
}
```

#### Send a `comment` object to `author_id`
| Not Implemented | Not Found | 
| --- | --- | 
| 501 | 404 |
| - | No author with the id of `{author_id}` exists on the server |
```json
```

#### Send a `follow` object to `author_id`
| Not Implemented | Not Found | 
| --- | --- | 
| 501 | 404 |
| - | No author with the id of `{author_id}` exists on the server |
```json
```


### GET `/authors/{author_id}/followers/`

Get a list of authors who are AUTHOR_ID’s followers.
| Success | Not Found | 
| --- | --- | 
| 200 | 404 |
| A list of followers of author with id `{author_id}` | No author with the id of `{author_id}` exists on the server |

```json
{
    "type": "followers",      
    "items":[
        {
            "type":"author",
            "id":"http://127.0.0.1:5454/authors/1d698d25ff008f7538453c120f581471",
            "url":"http://127.0.0.1:5454/authors/1d698d25ff008f7538453c120f581471",
            "host":"http://127.0.0.1:5454/",
            "displayName":"Greg Johnson",
            "github": "http://github.com/gjohnson",
            "profileImage": "https://i.imgur.com/k7XVwpB.jpeg"
        },
        {
            "type":"author",
            "id":"http://127.0.0.1:5454/authors/9de17f29c12e8f97bcbbd34cc908f1baba40658e",
            "host":"http://127.0.0.1:5454/",
            "displayName":"Lara Croft",
            "url":"http://127.0.0.1:5454/authors/9de17f29c12e8f97bcbbd34cc908f1baba40658e",
            "github": "http://github.com/laracroft",
            "profileImage": "https://i.imgur.com/k7XVwpB.jpeg"
        }
    ]
}
```

### GET `/authors/{author_id}/followers/{follower_author_id}`

Check if `FOREIGN_AUTHOR_ID` is a follower of `AUTHOR_ID`. Return `200 Ok` and follower information `FOREIGN_AUTHOR_ID` is a follower of `AUTHOR_ID`, otherwise `404 Not Found`
| Success | Not Found | 
| --- | --- | 
| 200 | 404 |
| The author `{follower_author_id}` that is a follower of author `{author_id}` | No author with the id of `{author_id}` exists on the server, or the author `{follower_author_id}` does not follow author `{author_id}` |

```json
{
    "url": "https://socialdistribution-t13.herokuapp.com/api/v1/authors/4",
    "type": "author",
    "displayName": "Bob Doyle",
    "github": "https://github.com/armiantos",
    "profileImage": "https://mystudybuddy.ai/assets/images/image05.png?v=97677daa",
    "id": "https://socialdistribution-t13.herokuapp.com/api/v1/authors/4"
}
```

### PUT `/authors/{author_id}/followers/{follower_author_id}`

Add `FOREIGN_AUTHOR_ID` as a follower of `AUTHOR_ID` (must be authenticated)

| Created | Updated | Not Found | 
| --- | --- | --- | 
| 200 | 204 | 404 |
| The author `{follower_author_id}` is added as a follower of author `{author_id}` | The author `{follower_author_id}` is updated as a follower of author `{author_id}` | No author with the id of `{author_id}` exists on the server, or no author with the id of `{follower_author_id}` exists on the server, |

### DELETE `/authors/{author_id}/followers/{follower_author_id}`

Remove `FOREIGN_AUTHOR_ID` as a follower of `AUTHOR_ID`

| Deleted | Not Found | 
| --- | --- | 
| 204 | 404 |
| The author `{follower_author_id}` is removed as a follower of author `{author_id}` | No author with the id of `{author_id}` exists on the server, or no author with the id of `{follower_author_id}` exists on the server, |

## Local accessible endpoints

In addition to endpoints mentioned above, local users can interact with the following endpoints

* [POST `/authors/{author_id}/posts/`](#post-authorsauthor_idposts)
* [DELETE `/authors/{author_id}/posts/{post_id}`](#delete-authorsauthor_idpostspost_id)
* [PUT `/authors/{author_id}/posts/{post_id}`](#put-authorsauthor_idpostspost_id)

### POST `/authors/{author_id}/posts/`

Creates a new post. `author_id` must match the logged in user (session or HTTP Basic Auth credentials)
```json
{
    "title": "A post title about a post about web dev",
    "description": "This post discusses stuff -- brief",
    "content_type": "text/plain",
    "content": "Þā wæs on burgum Bēowulf Scyldinga, lēof lēod-cyning, longe þrāge folcum gefrǣge (fæder ellor hwearf, aldor of earde), oð þæt him eft onwōc hēah Healfdene; hēold þenden lifde, gamol and gūð-rēow, glæde Scyldingas. Þǣm fēower bearn forð-gerīmed in worold wōcun, weoroda rǣswan, Heorogār and Hrōðgār and Hālga til; hȳrde ic, þat Elan cwēn Ongenþēowes wæs Heaðoscilfinges heals-gebedde. Þā wæs Hrōðgāre here-spēd gyfen, wīges weorð-mynd, þæt him his wine-māgas georne hȳrdon, oð þæt sēo geogoð gewēox, mago-driht micel. Him on mōd bearn, þæt heal-reced hātan wolde, medo-ærn micel men gewyrcean, þone yldo bearn ǣfre gefrūnon, and þǣr on innan eall gedǣlan geongum and ealdum, swylc him god sealde, būton folc-scare and feorum gumena. Þā ic wīde gefrægn weorc gebannan manigre mǣgðe geond þisne middan-geard, folc-stede frætwan. Him on fyrste gelomp ǣdre mid yldum, þæt hit wearð eal gearo, heal-ærna mǣst; scōp him Heort naman, sē þe his wordes geweald wīde hæfde. Hē bēot ne ālēh, bēagas dǣlde, sinc æt symle. Sele hlīfade hēah and horn-gēap: heaðo-wylma bād, lāðan līges; ne wæs hit lenge þā gēn þæt se ecg-hete āðum-swerian 85 æfter wæl-nīðe wæcnan scolde. Þā se ellen-gǣst earfoðlīce þrāge geþolode, sē þe in þȳstrum bād, þæt hē dōgora gehwām drēam gehȳrde hlūdne in healle; þǣr wæs hearpan swēg, swutol sang scopes. Sægde sē þe cūðe frum-sceaft fīra feorran reccan",
    "categories": "web, tutorial",
    "visibility": "PUBLIC",
    "unlisted": false,
}
```

### DELETE `/authors/{author_id}/posts/{post_id}`

Deletes an existing post. `author_id` must match the logged in user (session or HTTP Basic Auth credentials). Successful DELETE will return 204.


### PUT `/authors/{author_id}/posts/{post_id}`

Updates an existing post. `author_id` must match the logged in user (session or HTTP Basic Auth credentials)
```json
{
    "title": "A post title about a post about web dev",
    "description": "This post discusses stuff -- brief",
    "content_type": "text/plain",
    "content": "Þā wæs on burgum Bēowulf Scyldinga, lēof lēod-cyning, longe þrāge folcum gefrǣge (fæder ellor hwearf, aldor of earde), oð þæt him eft onwōc hēah Healfdene; hēold þenden lifde, gamol and gūð-rēow, glæde Scyldingas. Þǣm fēower bearn forð-gerīmed in worold wōcun, weoroda rǣswan, Heorogār and Hrōðgār and Hālga til; hȳrde ic, þat Elan cwēn Ongenþēowes wæs Heaðoscilfinges heals-gebedde. Þā wæs Hrōðgāre here-spēd gyfen, wīges weorð-mynd, þæt him his wine-māgas georne hȳrdon, oð þæt sēo geogoð gewēox, mago-driht micel. Him on mōd bearn, þæt heal-reced hātan wolde, medo-ærn micel men gewyrcean, þone yldo bearn ǣfre gefrūnon, and þǣr on innan eall gedǣlan geongum and ealdum, swylc him god sealde, būton folc-scare and feorum gumena. Þā ic wīde gefrægn weorc gebannan manigre mǣgðe geond þisne middan-geard, folc-stede frætwan. Him on fyrste gelomp ǣdre mid yldum, þæt hit wearð eal gearo, heal-ærna mǣst; scōp him Heort naman, sē þe his wordes geweald wīde hæfde. Hē bēot ne ālēh, bēagas dǣlde, sinc æt symle. Sele hlīfade hēah and horn-gēap: heaðo-wylma bād, lāðan līges; ne wæs hit lenge þā gēn þæt se ecg-hete āðum-swerian 85 æfter wæl-nīðe wæcnan scolde. Þā se ellen-gǣst earfoðlīce þrāge geþolode, sē þe in þȳstrum bād, þæt hē dōgora gehwām drēam gehȳrde hlūdne in healle; þǣr wæs hearpan swēg, swutol sang scopes. Sægde sē þe cūðe frum-sceaft fīra feorran reccan",
    "categories": "web, tutorial",
    "visibility": "PUBLIC",
    "unlisted": false,
}
```