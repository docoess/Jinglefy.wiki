# **Database Schema**

## `Users`

| Column Name     	| Data Type 	| Details                   	|
|-----------------	|-----------	|---------------------------	|
| id              	| integer   	| not null, primary key     	|
| username        	| string    	| not null                  	|
| email           	| string    	| not null, indexed, unique 	|
| hashed_password 	| string    	| not null                  	|

## `Songs`

| Column Name 	| Data Type 	| Details               	|
|-------------	|-----------	|-----------------------	|
| id          	| integer   	| not null, primary key 	|
| title       	| string    	| not null              	|
| album_id      | integer       | not null, foreign key         |
| track_num   	| integer   	| not null              	|
| song_link   	| string    	| not null              	|

* `album_id` references `Albums` table

## `Albums`

| Column Name  	| Data Type 	| Details               	|
|--------------	|-----------	|-----------------------	|
| id           	| integer   	| not null, primary key 	|
| title        	| string    	| not null              	|
| cover_img    	| string    	| not null              	|
| desc         	| string    	| not null              	|
| artist_id    	| integer   	| not null, foreign key 	|
| length       	| integer   	| not null              	|
| release_date 	| datetime  	| not null              	|

* `artist_id` references `Users` table


## `Likes`

| Column Name 	| Data Type 	| Details               	|
|-------------	|-----------	|-----------------------	|
| id          	| integer   	| not null, primary key 	|
| song_id     	| integer   	| not null, foreign key         |
| user_id     	| integer   	| not null, foreign key         |

* `song_id` references `Songs` table
* `user_id` references `Users` table

## `Playlists`

| Column Name 	| Data Type 	| Details               	|
|-------------	|-----------	|-----------------------	|
| id          	| integer   	| not null, primary key 	|
| title       	| string    	| not null              	|
| owner_id    	| integer   	| not null, foreign key         |
| cover_img   	| string    	| not null              	|

* `owner_id` references `Users` table

## `Playlist Songs`

| Column Name 	| Data Type 	| Details               	|
|-------------	|-----------	|-----------------------	|
| id          	| integer   	| not null, primary key 	|
| song_id     	| string    	| not null, foreign key 	|
| playlist_id 	| integer   	| not null, foreign key 	|
| created_at  	| datetime  	| not null              	|

* `song_id` references `Songs` table
* `playlist_id` references `Playlists` table