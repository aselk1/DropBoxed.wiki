# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `signup` modal/page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `login` modal/page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `signup` and `login` modals/pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on the  `login` or `signup` modal/pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent stories.
      * So that I can easily log out to keep my information secure.

## Files

### Upload files

* As a logged in user, I want to be able to upload new files.
  * When I'm on the `/new-files` page:
    * I can upload a new file directly from my computer (maximum file size stated).
    * Files can be made private so others cannot view them.
      * So that I can share files with the world

### Viewing Files

* As a logged in user, I want to be able to view/download files uploaded by others.
  * When I'm on the `/files` page:
    * I can view/download all files uploaded by other users
      * Private files will not show up.

* As a logged in user, I want to be able to view a specific file and its associated information.
  * When I'm on the `/files/:id` page:
    * I can view the content of the file, as well as the associated file info.
      * So that I can read more info about the file before downloading it.

### Updating Files

* As a logged in user, I want to be able to edit my files by clicking an Edit button associated with the file where the file appears on screen.
  * When I'm on the `/files` or `/files/:id` pages:
    * I can click "Edit" to make permanent changes to files I have posted.
      * So that I can fix any errors I make in my file submission.

### Deleting Files

* As a logged in user, I want to be able to delete my files by clicking a Delete button associated with the file where the file appears on screen.
  * When I'm on the `/files` or `/files/:id` pages:
    * I can click "Delete" to permanently delete a file I have posted.
      * So that when I realize I shouldn't have publicly shared something, I can easily remove it.

## Folders

### Adding Folders

* As a logged in user, I want to be able to create new folders of files.
  * When I'm on the `/new-folders` page:
    * I can create a new folder and choose what files to put inside of it.
    * Folders can be made private so others cannot view them.
      * So that I can share files with the world

### Viewing Folders

* As a logged in user, I want to be able to view folders created by others.
  * When I'm on the `/folders` page:
    * I can view all folders created by other users
      * Private folders will not show up.

* As a logged in user, I want to be able to view a specific folder and its associated information/files.
  * When I'm on the `/folders/:id` page:
    * I can view the content of the folder, as well as the associated folder info.
      * So that I can read more info about the folder.

### Updating Folders

* As a logged in user, I want to be able to edit my folders by clicking an Edit button associated with the folder where the folder appears on screen.
  * When I'm on the `/folders` or `/folders/:id` pages:
    * I can click "Edit" to make permanent changes to folders I have created.
      * So that I can fix any errors I make in my folder creation and add/remove files from them.

### Deleting Folders

* As a logged in user, I want to be able to delete my folders by clicking a Delete button associated with the folder where the folder appears on screen.
  * When I'm on the `/folders` or `/folders/:id` pages:
    * I can click "Delete" to permanently delete a folder I have created.
    * Deleting folders will not automatically delete all files within the folders from the application.
    * Files must be permanently deleted separately.
      * So that when I realize I made a mistake, I can easily remove it.