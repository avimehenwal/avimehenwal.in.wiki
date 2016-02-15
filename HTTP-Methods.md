
(also often called “the verb”) tells the server what the clients wants to do with the requested page. The following methods are very common: [Http Codes details](https://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html)

##### 1. GET Read
The browser tells the server to just get the information stored on that page and send it. This is probably the most common method.

##### 2. POST Create
The browser tells the server that it wants to post some new information to that URL and that the server must ensure the data is stored and only stored once. This is how HTML forms usually transmit data to the server.
- POST is non-idempotent.
- Used when url is not known but url-factory is known.

##### 3. PUT Update
Similar to POST but the server might trigger the store procedure multiple times by overwriting the old values more than once. Now you might be asking why this is useful, but there are some good reasons to do it this way. Consider that the connection is lost during transmission: in this situation a system between the browser and the server might receive the request safely a second time without breaking things. With POST that would not be possible because it must only be triggered once.
- PUT is `idempotent`. implies putting a resource completely replacing whatever is available at the given URL with a different thing.
- By this argument, PUT is for creating when you know the URL of the thing you will create

##### 4. DELETE Remove
Remove the information at the given location.

##### 5. OPTIONS
Provides a quick way for a client to figure out which methods are supported by this URL. Starting with Flask 0.6, this is implemented for you automatically.

##### 6. HEAD
The browser tells the server to get the information, but it is only interested in the headers, not the content of the page. An application is supposed to handle that as if a GET request was received but to not deliver the actual content. In Flask you don’t have to deal with that at all, the underlying Werkzeug library handles that for you.


Now the interesting part is that in HTML4 and XHTML1, the only methods a form can submit to the server are GET and POST. But with JavaScript and future HTML standards you can use the other methods as well. Furthermore HTTP has become quite popular lately and browsers are no longer the only clients that are using HTTP. For instance, many revision control system use it.