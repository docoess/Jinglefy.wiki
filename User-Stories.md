# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a home page.
      * So that I can easily log out to keep my information secure.

## Songs

### Creating Songs

* As a logged in user, I want to add a song to one of my albums.
  * When I'm on the `/albums/:id` page for an album I have created:
    * I can click on the "Add Songs" button to be taken to a form where I can upload the title and audio file for up to 10 songs I have created
      * After successfully completing the form with valid data:
        * I would like to be redirected to the album with the new songs.
          * So that I know my songs are available to be listened to.
      * When invalid data is entered on the new songs form:
        * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid data.
          * So that I can try again without having to re-enter data that I previously successfully entered.

### Viewing Songs

* As a logged in _or_ logged out user, I want to listen to a song.
  * When I'm on the `/album/:id` page for any album or a `/playlists/:id` page for one of my playlists:
    * I can click on a play symbol next to any song to have it start playing.
      * So that I can enjoy some nice music.

### Updating Songs

* As a logged in user, I want to update information about one of my songs.
  * When I'm on any page where I can view a song I created:
    * I can click on a drop down menu for a song I created, and click on an "Edit song" button to be taken to a form to update my song title and audio file.
      * After successfully completing the form with valid data:
        * I would like to be redirected to the album with the updated song.
          * So that I can see that my song has been successfully updated.
      * When invalid data is entered on the edit song form:
        * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid data.
          * So that I can try again without having to re-enter data that I previously successfully entered.

### Deleting Songs

* As a logged in user, I want to delete one of my songs.
  * When I'm on the any page where I can view a song I created:
    * I can click on a drop down menu for a song, and click on a "Delete song" button to remove the song.
      * So that I can prevent further listening of my song.

## Albums

### Creating Albums

* As a logged in user, I want to create a new album in order to upload a song.
  * When I'm on the `/albums/new` page:
    * I would like to be able to enter my album's title and description, as well as upload a cover image in a user friendly form.
      * On successful completion of the new album form:
        * I would like to be redirected to the page for my newly created album.
          * So that I can start uploading songs
      * When I enter invalid data on the new-album form:
        * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid data.
          * So that I can try again without having to re-enter data that I previously successfully entered.

### Viewing Albums

* As a logged in _or_ logged out user, I want to be able to view a selection of the most recent albums.
  * When I'm on the `/albums` page:
    * I can view a selection of [update number] albums.
      * So that I can browse and discover new music.

* As a logged in _or_ logged out user, I want to be able to view a specific album and the songs contained within.
  * When I'm on the `/albums/:id` page:
    * I can view the songs and information of the selected album, as well as listen to the songs of the album.
      * So that I can enjoy listening to music.

### Updating Albums

* As a logged in user, I want to update an album that I have created.
  * When I'm on the `/albums/:id` page for an album I have created:
    * I can click "Edit" to be taken to a form where I can re-enter the title, description, and cover image of my album.
      * On a successful submission:
        * I would like to be redirected to my album's page, where I can see the updated data.
          * So that I can change information about my album when needed.
      * When I enter invalid data:
        * I would like the websites to inform me of which fields are invalid, and repopulate the form with my valid entries.
          * So that I can try again without needing to refill forms I entered valid data into.

### Deleting Albums

* As a logged in user, I want to delete an album that I have created.
  * When I'm on the `/albums/:id` page for an album I have created:
    * I can click "Delete" to permanently delete an album I have created.
      * So that I can remove my album from the internet when I don't want people listening to my music anymore.
      

## Likes

### Viewing Likes

* As a logged in _or_ logged out user, I want to be able to see the likes for each song.
  * When I'm on any page where I can see songs: 
    * I can see the likes for each song displayed next to it.
      * So that I can know how popular a song is.

### Creating Likes

* As a logged in user, I want to be able to like a song.
  * When I'm on any page where I can see songs:
    * I can click on a drop down menu next to a song, and click a "Like song" button.
      * So that I can share my love for a song to the world

### Updating Likes

* As a logged in user, I want to be able to unlike a song.
  * When I'm on any page where I can see songs:
    * I can click on a drop down menu next to a song I have liked, and click a "Unlike song" button.
      * So that I can change my opinion on a song once I have had a change of heart

## Playlists

### Creating Playlists

* As a logged in user, I want to be able to create a new playlist.
  * When I'm on the `/new-playlist` page:
    * I can title and create a new empty playlist.
      * So that I can add individual songs to it.

### Viewing Playlists

* As a logged in user, I want to be able to view all of my created playlists.
  * When I'm on the `/playlists` page:
    * I can view a chronologically descending list of my playlists.
      * So that I can choose which one to listen to or edit/delete.

* As a logged in user, I want to be able to view a specific playlist and its associated songs.
  * When I'm on the `/playlists/:id` page:
    * I can view a chronologically ascending list of songs on the specified playlist.
      * So that I can play any song on the playlist.

### Updating Playlists

* As a logged in user, I want to be able to update my playlists by clicking an Update button associated with a specific playlist on the playlist's details page.
  * When I'm on the `/playlists/:id` page:
    * I can click "Edit" to make permanent changes to the playlist's tracks.
      * So that I can add or remove individual songs from a playlist.