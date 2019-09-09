# Database Schema

## **`users`**
|   Column Name   | Data Type |             Details            |
|:---------------:|:---------:|:------------------------------:|
|      `id`       |  integer  | not null, primary key, indexed |
|   `first_name`  |   string  |            not null            |
|   `last_name`   |   string  |            not null            |
|     `email`     |   string  |        not null, unique        |
|`password_digest`|   string  |            not null            |
| `session_token` |   string  |        not null, unique        |
|   `education`   |   string  |                                |
|    `location`   |   string  |                                |
|    `birthday`   |  datetime |                                |
|     `gender`    |   string  |            not null            |
|    `about_me`   |    text   |                                |

* index on `email, unique: true`
* index on `session_token, unique: true`
* Users can have many friends, posts, comments, and likes

## **`posts`**
|  Column Name  | Data Type |             Details            |
|:-------------:|:---------:|:------------------------------:|
|      `id`     |  integer  | not null, primary key, indexed |
|     `body`    |    text   |            not null            |
|  `author_id`  |  integer  | not null, foreign key, indexed |
| `location_id` |  integer  | not null, foreign key, indexed |

* `author_id` references `users`
* `location_id` references `users`, tells if the post was made on someone's wall or their own

## **`comments`**
| Column Name | Data Type |             Details            |
|:-----------:|:---------:|:------------------------------:|
|     `id`    |  integer  | not null, primary key, indexed |
|    `body`   |    text   |            not null            |
| `author_id` |  integer  |        not null, indexed       |
| `parent_id` |  integer  |             indexed            |
|  `post_id`  |  integer  |             indexed            |

* `author_id` references `users`
* `parent_id` references `comments` for parent comment
* `post_id` references `posts`

## **`likes`**
|  Column Name | Data Type |             Details            |
|:------------:|:---------:|:------------------------------:|
|     `id`     |  integer  | not null, primary key, indexed |
|   `user_id`  |  integer  |        not null, indexed       |
|   `post_id`  |  integer  |             indexed            |
| `comment_id` |  integer  |             indexed            |
|  `reaction`  |  string   |            not null            |

* `post_id` references `posts`
* `comment_id` references `comments`
* `user_id` references `users`

## **`friendships`**
|  Column Name  | Data Type |             Details            |
|:-------------:|:---------:|:------------------------------:|
|      `id`     |  integer  | not null, primary key, indexed |
|  `sender_id`  |  integer  |      not null, foreign key     |
| `receiver_id` |  integer  |      not null, foreign key     |
|   `accepted`  |  boolean  |   not null, `default: false`   |

* `sender_id` and `receiver_id` references `users`
* Provides the association between two people as friends
* unique index on `sender_id` and `receiver_id`

## **`friend requests`**
