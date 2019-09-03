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
|    `birthday`   |  datetime |            not null            |
|     `gender`    |   string  |            not null            |
|    `about_me`   |    text   |                                |

* index on `email, unique: true`
* index on `session_token, unique: true`

## **`posts`**
|  Column Name  | Data Type |             Details            |
|:-------------:|:---------:|:------------------------------:|
|      `id`     |  integer  | not null, primary key, indexed |
|     `body`    |    text   |            not null            |
|  `author_id`  |  integer  | not null, foreign key, indexed |
| `location_id` |  integer  | not null, foreign key, indexed |

## **`comments`**
| Column Name | Data Type |             Details            |
|:-----------:|:---------:|:------------------------------:|
|     `id`    |  integer  | not null, primary key, indexed |
|    `body`   |    text   |                                |
| `author_id` |  integer  |        not null, indexed       |
| `parent_id` |  integer  |             indexed            |
|  `post_id`  |  integer  |             indexed            |

## **`likes`**
|  Column Name | Data Type |             Details            |
|:------------:|:---------:|:------------------------------:|
|     `id`     |  integer  | not null, primary key, indexed |
|   `user_id`  |  integer  |        not null, indexed       |
|   `post_id`  |  integer  |             indexed            |
| `comment_id` |  integer  |             indexed            |
|  `reaction`  |  string   |            not null            |

## **`friends`**
|  Column Name | Data Type |             Details            |
|:------------:|:---------:|:------------------------------:|
|     `id`     |  integer  | not null, primary key, indexed |
|  `first_id`  |  integer  |        not null, indexed       |
|  `second_id` |  integer  |        not null, indexed       |

