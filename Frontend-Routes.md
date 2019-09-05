## Frontend Routes
Our components are organized as follows:
+ `Root`
  + `App`
    + Dynamic Component

The Application is split between the splash pages and the notebook application.
  * The splash pages all share roughly the same layout.
    * A Navbar, with logo, dropdown menus for plans, features, and about us, and a link to help/learning. Followed by signup/login buttons.
    * Panels of information make up the main body.
    * A footer with links exists at the bottom.
  * The notebook application "pages" retain almost the same format throughout.
    * Upon signup/login, this format appears.
    * An expandable sidebar on the left.
    * A dynamic main section that will be outlined below.

### Splash
+ `/`
  + `Splash`
+ `/login`
  + `SessionForm`
+ `/signup`
  + `SessionForm`
+ `/plans`
  + `placeholder`
+ `/features`
  + `placeholder`
+ `/help`
  + `placeholder`
+ `/about`
  + `placeholder`

### Notebook
+ `/notebooks`
  + `sideBar`
  + `Splash`
+ `/notes`
  + `sideBar`
  + `placeholder`
+ `/starred`
  + `sideBar`
  + `placeholder`
+ `/tags`
  + `sideBar`
  + `placeholder`
+ `/shared`
  + `sideBar`
  + `placeholder`
+ `/trash`
  + `sideBar`
  + `placeholder`
