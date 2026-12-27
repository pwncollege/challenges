Now that your server can establish connections, it's time to have your first full exchange with a client.
In this challenge, your goal is to send a fixed HTTP response (`HTTP/1.0 200 OK\r\n\r\n`) to any client that connects.

In HTTP, the client speaks first: as soon as it connects, it sends a request.
Before responding, use the [read](https://man7.org/linux/man-pages/man2/read.2.html) syscall to receive that request from the file descriptor returned by `accept`.
You don't need to do anything with its contents yet, but you do need to read it: if a connection is closed while received data is still unread, Linux resets the connection, and the client may never see your response.

Next, use the [write](https://man7.org/linux/man-pages/man2/write.2.html) syscall to send your response over that same file descriptor.
It requires a file descriptor, a pointer to a data buffer, and the number of bytes to write.

Finally, use the [close](https://man7.org/linux/man-pages/man2/close.2.html) syscall, which takes only a file descriptor, to end the connection.
This response doesn't tell the client how long it is, so closing the connection is how the client knows it has received everything.
