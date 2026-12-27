In this challenge, your server evolves to handle dynamic content based on HTTP GET requests.
Instead of ignoring the request you [read](https://man7.org/linux/man-pages/man2/read.2.html) from the client, you will now use it to decide what to send back.

The first line of the request, called the request line, looks like this: `GET /path/to/file HTTP/1.1`.
The part between the two spaces is the URL path, and in this challenge it is the absolute path of the file the client is asking for.

Once you have extracted the path, use the [open](https://man7.org/linux/man-pages/man2/open.2.html) syscall to open that file for reading, [read](https://man7.org/linux/man-pages/man2/read.2.html) its contents into memory, and [close](https://man7.org/linux/man-pages/man2/close.2.html) it.
Keep in mind that `open` expects a null-terminated string, while the path in the request is followed by a space.

Then send your response using two [write](https://man7.org/linux/man-pages/man2/write.2.html) syscalls: first the same `HTTP/1.0 200 OK\r\n\r\n` as before, then the contents of the file.
Make sure to send only as many bytes as you actually read from the file.
Finally, [close](https://man7.org/linux/man-pages/man2/close.2.html) the connection to the client.

This marks a significant step toward interactivity, as your server begins tailoring its output rather than simply echoing a static message.
