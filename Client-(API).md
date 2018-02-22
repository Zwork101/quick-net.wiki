# [quicknet.client.QClient](https://github.com/Zwork101/quick-net/blob/master/quicknet/client.py#L14) API

## attributes

  * buffer_size **|** `int` **|** Whatever was passed into `buffer_size` (see below)
  * ip **|** `str` **|** Whatever was passed into `ip` (see below)
  * port **|** `int` **|** Whatever was passed into `port` (see below)
  * running **|** `bool` **|** Set to False when created, Set to True when you call `run`, and when False,
  it stops the `run` method
  * tasks **|** `queue.Queue` **|** *Not used anymore*
  
### [\_\_init\_\_(self, ip: str, port: int, buffer_size: int=2047, family: int=socket.AF_INET, type: int=socket.SOCK_STREAM, timeout=.5):](https://github.com/Zwork101/quick-net/blob/master/quicknet/client.py#L16)
  
  * ip **|** `str` **|** IP is the addr of the target computer, in which QServer is running on.
  * port **|** `int` **|** The port, that the target QServer is running on.
  * buffer_size **|** `int` **|** How many bytes of data it can read and send at a time.
  * family & type **|** `int` **|** The type of socket used for communication see the [socket lib](https://docs.python.org/3/library/socket.html) for details.
  * timeout **|** `number` **|** How long the socket will wait for more information (in seconds).

## [error_handler(callback=None)](https://github.com/Zwork101/quick-net/blob/master/quicknet/client.py#L31)

  This is the same as [quicknet.server.QServer.error_handler](https://github.com/Zwork101/quick-net/blob/master/quicknet/server.py#L31)


  