# Database Schema
Visual Representation: [dbdiagram.io](https://dbdiagram.io/d/5ce4af2f1f6a891a6a65662e)


## **`users`**

| Column Name | Data Type | Details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `username` | string | not null, indexed, unique |
| `email` | string | not null, indexed, unique |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`



## **`playlists`**

| Column Name | Data Type | Details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `name` | string | not null |
| `public` | boolean | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |



## **`tracks`**

| Column Name | Data Type | Details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `title` | string | not null |
| `performed_by` | string | - |
| `written_by` | string | - |
| `produced_by` | string | - |

* index on `title`



## **`artists`**

| Column Name | Data Type | Details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `name` | string | not null |
| `images` | array | - |
| `bio` | text | - |
| `social_media` | array | - |

* index on `name`


## **`albums`**

| Column Name | Data Type | Details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `title` | string | not null |
| `cover` | image | not null |

* index on `title`


## **`genres`**

| Column Name | Data Type | Details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `name` | string | not null, unique |

index on `name`


# Join Tables

## **`user_followers`**

| Column Name | Data Type | Details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `user_id` | integer | not null |
| `follower_id` | integer | not null |



## **`user_playlists`**

| Column Name | Data Type | Details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `user_id` | integer | not null |
| `playlist_id` | integer | not null |



## **`playlist_tracks`**

| Column Name | Data Type | Details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `playlist_id` | integer | not null |
| `track_id` | integer | not null |


## **`track_artists`**

| Column Name | Data Type | Details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `track_id` | integer | not null |
| `artist_id` | integer | not null |


## **`track_albums`**

| Column Name | Data Type | Details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `album_id` | integer | not null |
| `track_id` | integer | not null |


## **`track_genres`**

| Column Name | Data Type | Details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `track_id` | integer | not null |
| `genre_id` | integer | not null |


## **`user_followers`**

| Column Name | Data Type | Details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `artist_id` | integer | not null |
| `album_id` | integer | not null |
