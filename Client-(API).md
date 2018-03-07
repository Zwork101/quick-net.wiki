# [quicknet.client.QClient](https://github.com/Zwork101/quick-net/blob/master/quicknet/client.py#L14) API

## inherits

  * [threading.Thread](https://docs.python.org/3/library/threading.html#threading.Thread)
  * [quicknet.event.EventThreader](https://github.com/Zwork101/quick-net/blob/master/quicknet/event.py#L7)

## attributes

  * buffer_size **|** `int` **|** Whatever was passed into `buffer_size` (see below)
  * ip **|** `str` **|** Whatever was passed into `ip` (see below)
  * port **|** `int` **|** Whatever was passed into `port` (see below)
  * running **|** `bool` **|** Set to False when created, Set to True when you call `run`, and when False,
  it stops the `run` method
  * tasks **|** `queue.Queue` **|** Not used anymore
  * sock **|** `socket.socket` **|** The socket used to communicate with the server
  * ssl **|** `bool` **|** If True, the socket uses a form of ssl
  
### [\_\_init\_\_(self, ip: str, port: int, buffer_size: int=2047, family: int=socket.AF_INET, type: int=socket.SOCK_STREAM, use_ssl: bool=True, ssl_data: dict=None)](https://github.com/Zwork101/quick-net/blob/master/quicknet/client.py#L16)
  
  * ip **|** `str` **|** IP is the addr of the target computer, in which QServer is running on.
  * port **|** `int` **|** The port, that the target QServer is running on.
  * buffer_size **|** `int` **|** How many bytes of data it can read and send at a time.
  * family & type **|** `int` **|** The type of socket used for communication see the [socket lib](https://docs.python.org/3/library/socket.html) for details.
  * use_ssl **|** `bool` **|** If True, the socket will be wrapped to use ssl, using `ssl_data`
  * ssl_data **|** `dict` **|** The kwargs to be passed into [wrap_socket](https://docs.python.org/3/library/ssl.html#ssl.wrap_socket)

## [error_handler(callback=None)](https://github.com/Zwork101/quick-net/blob/master/quicknet/client.py#L31)

  This is the same as [quicknet.server.QServer.error_handler](https://github.com/Zwork101/quick-net/blob/master/quicknet/server.py#L31)

## [call(self, handler: str, *args, **kwargs)](https://github.com/Zwork101/quick-net/blob/master/quicknet/client.py#L40)

  This function sends a event to the server, and passes in the supplied data (in args and kwargs) to that
  function on the server. This function can't send more data, then the amount of data it can receive.

  * handler **|** `str` **|** The name of the event_handler to be called on the server
  * args & kwargs **|** `tuple` & `dict` **|** Data to be sent to the event handler

## [run(self)](https://github.com/Zwork101/quick-net/blob/master/quicknet/client.py#L49)

  This starts a loop, constantly checking for information from the server. When it receives some, it 
  will trigger the event_handler, if one exists. If you want to run this as a thread, do `.start()` 
  instead of `.run()`

## [quit(self)](https://github.com/Zwork101/quick-net/blob/master/quicknet/client.py#L70)

  Closes the socket, and peacefully ends the run loop. If it was run as a thread, the thread will 
  stop.
  