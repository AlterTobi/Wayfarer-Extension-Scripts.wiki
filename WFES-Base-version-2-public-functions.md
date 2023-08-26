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

### createNotification(msg[, color])
create a notification message in lower right corner
| param | type | description |
| --- | --- | --- |
| msg | string | the message string  |
| color | string, optional | background color, must be one of "red", "blue", "orange", "green", default is "green" |

### hasMinVersion(minversion)
returns true if version of wfes-Base is greater or equal minversion

### waitForElem(selector, maxWaitTime = 5000) - Promise
wait until a DOM element appears
| param | type | description |
| --- | --- | --- |
| selector| string | the query selector of the element |
| maxWaitTime | integer, optional | max time to wait for element in ms, default = 5 seconds  |
