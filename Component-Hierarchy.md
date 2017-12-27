# αperture Component Hierarchy

## General
* `Root`
  * App
    * Navbar
    * Main
    * Footer

### Navbar
* `Navbar`
  * Components
    * `NavSessionContainer`
    * `NavSession`
    * State: `session`

### Session
* `Session`
  * `SessionFormContainer`
  * `SessionForm`
  * Routes: `/#/login`, `/#/signup`

### Users
* `Home`
  * Route: `/`
  * State: `session`
  * Components
    * `ImageIndexContainer` + `ImageIndex` (for MainPage/Discover)
* `UserProfileContainer` + `UserProfile`
  * Route: `/:username`
  * State: `session` + `user`
  * Components
    * `UserProfile`
    * `ImageIndexContainer` + `ImageIndex` (for profile page images)

### Images
* `ImageIndexContainer` + `ImageIndex`
   * State: `photos`
* `ImageItemContainer` + `ImageItem`
   * State: `photos`
   * Route: `/#/photos/:id`

### Upload Form
* `UploadFormContainer` + `UploadForm`
   * State: `photo`
   * Route: `/#/:username/upload`