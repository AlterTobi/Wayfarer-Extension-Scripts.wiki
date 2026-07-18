# getter

_all functions are prefixed by **window.wfes.g**_

### baseVersion()
returns wfes-Base's version
### canAppeal()
### curentPage() - since v2.5.0
returns a constant for the current page, see wfPages()
### edit()
### drafts() - since v2.9
### ~~logStorageName() - since v2.3.0~~
~~returns IDB storage name for notification log messages~~
### isLoggedIn()
false if user is not logged in
### isPage(...PAGES) - since v2.5.0
param: one or more constants from wfPages()
returns true, if current page one of ...pages, false otherwise
### livePois() - since v2.8
returns live poi data from radius in map
### loginConfig() - since v2.9
data available when not logged in
### mapData() - since v2.7.1
returns wayspot info from map

datails are depending on zoom level
### nominationDetail()
returns details of selected nomination
### nominationsList()
returns the nominations list
### messages()
### poiDetails() - since v2.8
data for selected wayspot in mao
### poiImages() - since v2.8
image data for selected wayspot in mao
### properties()
### reviewAppeal()
### reviewDecision()
### reviewPageData()
### settings()
### showcase()
### submitAvailable() - since v2.9
number of open submits (new, edit, photo, ...)
### userId()
returns a hash, based on user's email
### wfPages()
returns object of constants for the various pages
{ HOME, REVIEW, PROFILE, MANAGE, MANAGE_DETAIL, PROPERTIES, SETTINGS, HELP}
### wfVersion()
