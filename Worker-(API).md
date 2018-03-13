# [quicknet.worker.ClientWorker](https://github.com/Zwork101/quick-net/blob/master/quicknet/worker.py#L10) API

## inherits
  
  * [threading.Thread](https://docs.python.org/3/library/threading.html#threading.Thread)

## attributes
  
  * conn **|** `socket.socket` **|** The socket connected to the client's machine.
  * addr **|** `tuple` **|** The client's connection information.
  * server **|** `quicknet.server.QServer` **|** The server this worker belongs to.
  * closed **|** `bool` **|** True is the worker is running, False other wise.
  * info **|** `dict` **|** Designated area to store information about the client.
  * shared **|** `dict` **|** Information that can see and and modified if `lock_sharing` is `False`.
  * lock_sharing **|** `bool` **|** If `False`, client can set and delete variables. If `True`, only can see.

### [\_\_init\_\_(self, id: str, conn: socket.socket, manager)](https://github.com/Zwork101/quick-net/blob/master/quicknet/worker.py#L12)

  * id **|** `str` **|** The ID of the worker, also the thread's name, so can be accessed with `.name`.
  * conn **|** `socket.socket` **|** A socket with a connection to the target client.
  * manager **|** `quicknet.server.QServer` **|** The server this client belongs too.

### [send(self, data: bytes or str)](https://github.com/Zwork101/quick-net/blob/master/quicknet/worker.py#L26)

  This function sends data to the client. Checks the data to make sure it isn't too much. In 
  addition to that, it checks to make sure it's running. If either of those conditions are not
  met, an error will be raised. If the data is a string, it encode it with UTF-8. This should
  almost never be called directly.

  * data **|** `str` or `bytes` **|** The data to be sent to the client.

### [run(self)](https://github.com/Zwork101/quick-net/blob/master/quicknet/worker.py#L37)

  Listens to information from the client, parses it, then emits the event to the server. This can also,
  and should, be run as a thread, by calling it instead by `.start()` When the client disconnects, the
  loop will stop, causing the thread to die with it.

### [emit(self, handler, *args, **kwargs)](https://github.com/Zwork101/quick-net/blob/master/quicknet/worker.py#L58)

  Sends an event to the client, with the handler being the event name, and `args` and `kwargs` being
  the data sent to the client. This is the correct way to send information to the client. Can't send
  more data then it the server's buffer_size, closed be False.

 * handler **|** `str` **|** The name of the event_handler to be called on the client.
 * args & kwargs **|** `tuple` & `dict` **|** Data to be sent to the event handler.

### [quit(self)](https://github.com/Zwork101/quick-net/blob/master/quicknet/worker.py#L62)

  Safely stop the thread, and close connection (if not dead already). An error will be raised if you try
  to quit while it's not running. 
