### My SSL cert pinning is not working on iOS

Q: I'm trying to setup SSL cert pinning. It's working on Android, but failing on iOS "Cancelled". What's the problem?

A: If it's working on Android but not on iOS it's most likely because you're using a Base64 (PEM formatted) cert (in your App, not the server side). Please [read the docu for further details](https://github.com/silkimen/cordova-plugin-advanced-http#enablesslpinning).
