Shown below are the **frontend routes** for the VinFlix web application.

The _hook components_ are structured as such:

* #### `Root`
    * #### `App`
        * #### `NavBar`
        * #### `High-Order Components`
        * #### `Footer`

***
Note: High Order components (HOC) denote the various components (create account, login, browse) that will render between the navigation bar and footer components. The following routes are defined in `App` and are followed by the components that will be rendered. Arrows (-->) denote subcomponents.

* `/` - Splash
* `/signup` - NewUserForm
* `/login` - SessionForm
* `/browse` - FeaturedVideo, VideoIndex --> VideoRow --> VideoContainer
* `/watch/:video_id` - VideoDisplay
* `/search` - SearchIndex --> VideoRow --> VideoContainer







