If you want to use the `multipart` serializer option you need to ensure that following Web APIs are implemented in the web view:

* [Blob API](https://developer.mozilla.org/en-US/docs/Web/API/Blob)
* [FileReader API](https://developer.mozilla.org/en-US/docs/Web/API/FileReader)
* [TextEncoder API](https://developer.mozilla.org/en-US/docs/Web/API/TextEncoder)
* [FormData API](https://developer.mozilla.org/en-US/docs/Web/API/FormData)

If [FormData.entries()](https://developer.mozilla.org/en-US/docs/Web/API/FormData/entries) is not implemented on your target audience's devices (you can check on [caniuse.com](https://caniuse.com/#search=formdata%20entries)), you can also use a ponyfill which is shipped with this plugin e.g. `new cordova.plugin.http.ponyfills.FormData()`. But be aware that these FormData instances are meant to be used for this plugin only. If you try to submit them via XMLHttpRequest or Fetch API, it won't work.