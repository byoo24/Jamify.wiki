# Database Schema
Visual Representation: [dbdiagram.io](https://dbdiagram.io/d/5ce4af2f1f6a891a6a65662e)


## **`USERS`**

| Column Name | Data Type | Details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `username` | string | not null, indexed, unique |
| `email` | string | not null, indexed, unique |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique |
| `gender` | string | - |
| `date_of_birth` | date | - |
| `country` | string | - |
| `phone_number` | string | - |
| `following_id` | int | foreign_key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

* foreign key `following_id` => `USERS.id`       
    <!-- User follows many Users -->



## **`PLAYLISTS`**

| Column Name | Data Type | Details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `name` | string | not null |
| `author_id` | string| not null, foreign key |
| `public` | boolean | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* foreign key `author_id` => `USERS.id`


## **`follower_playlists (joins table)`**

| Column Name | Data Type | Details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `follower_id` | integer | not null, foreign key |
| `playlist_id` | integer | not null, foreign key |

* foreign key `follower_id` => `USERS.id`
* foreign key `playlist_id` => `PLAYLISTS.id`


## **`SONGS`**

| Column Name | Data Type | Details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `title` | string | not null |
| `album_id` | integer | not null, foreign key |
| `author_id` | integer | not null, foreign key |
| `featured_id` | integer | not null, foreign key |
| `genre_id` | integer | not null, foreign key |
| `performed_by` | string | - |
| `written_by` | string | - |
| `produced_by` | string | - |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on `title`

* foreign key `author_id` => `USERS.id`
* foreign key `featured_id` => `USERS.id`
* foreign key `album_id` => `ALBUMS.id`
* foreign key `genre_id` => `GENRE.id`


## **`playlist_songs (joins table)`**

| Column Name | Data Type | Details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `playlist_id` | integer | not null, foreign key |
| `song_id` | integer | not null, foreign key |

* foreign key `playlist_id` => `PLAYLISTS.id`
* foreign key `song_id` => `SONGS.id`


## **`ARTISTS`**

| Column Name | Data Type | Details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `name` | string | not null |
| `genre_id` | integer | not null, foreign key |
| `images` | array | - |
| `bio` | text | - |
| `social_media` | array | - |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on `name`
* foreign key `genre_id` => `GENRES.id`



## **`ALBUMS`**

| Column Name | Data Type | Details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `artist_id` | integer | not null, foreign key |
| `genre_id` | integer | not null, foreign key |
| `title` | string | not null |
| `cover` | image | not null |
| `copyright` | text | - |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on `title`

* foreign key `artist_id` => `ARTISTS.id`
* foreign key `genre_id` => `GENRES.id`



## **`GENRE`**

| Column Name | Data Type | Details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `category` | string | not null, unique |


index on `category`

