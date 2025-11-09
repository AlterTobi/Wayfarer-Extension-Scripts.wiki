# public functions
_all functions are prefixed by **window.wfes.f**_

### addCSS(id, styles)
Add CSS-Element to document's head section as long it does not yet exist.
| param | description |
| --- | --- |
| id | id for HTML style tag |
| styles | text containing the CSS |

### localSave(name, content) - Promise
Save content as name in IndexedDB in a localStorage compatible way (name-value-pairs)

### localGet(name, content="") - Promise
- get saved data from IndexedDB in a localStorage compatible way (name-value-pairs)
- if data not exists in IDB, try to get it from localStorage and move it to IDB
- return _content_ if nothing exists

### localStorageSave = (name, content) - Promise
Save content as name in localStorage

### localStorageGet(name, content="") - Promise
get saved data from localStorage, or content if nothing exists

### sessionGet(name, content="") - Promise
get saved data from sessionStorage, or _content_ if nothing exists

### sessionSave(name, content) - Promise
Save content as name in sessionStorage

### makeIDbasedDictionary(itemlist)
return id based dict from itemlist

### createNotification(msg[, color], [callbackConfig])
create a notification message in lower right corner
| param | type | Version | description |
| --- | --- | --- | --- |
| msg | string\|array | 2.4 | the message string or an array of strings (since 2.4) |
| color | string, optional | 2.0 | background color, must be one of "red", "blue", "orange", "fuchsia", "green", default is "green" |
| callbackConfig | object, optional | 2.3 | optional callback funktion with parameters, see below |

Since Base 2.3 it's possible to have an optional callback. Notification will display a button 

    callbackConfig {
      callback: Function  : required - the function to call
      params: Array : optional - parameters for the callback function
      icon: String : optional - one of "play", "search", "renew", 
      autoclose: number : optional - number of seconds before notification closes automatically
    }

(more icons added on request, must be from material font)

Starting with version 2.4 message can be either a single string or an array of strings. If an array is provided, each string will be displayed on a new line.

### hasMinVersion(minversion)
returns true if version of wfes-Base is greater or equal minversion

### waitForElem(selector, maxWaitTime = 5000) - Promise
wait until a DOM element appears
| param | type | description |
| --- | --- | --- |
| selector| string | the query selector of the element |
| maxWaitTime | integer, optional | max time to wait for element in ms, default = 5 seconds  |
