
* <tt>**protocol irc**</tt> Protocol name (REQUIRED)
* <tt>**nick**</tt> Bot nick (REQUIRED)
* <tt>**channels**</tt> Channels to join (separated by spaces)
* <tt>**modes**</tt> [User modes](http://tools.ietf.org/html/rfc2812#section-3.1.5)
* <tt>**notice**</tt> <tt>1</tt> Whether private replies should use NOTICE or PRIVMSG
* <tt>**auth**</tt> IRC auth credentials
	* <tt>**nick**</tt> <tt>same as **nick** above</tt> AUTH Nickname
	* <tt>**password**</tt> AUTH password
* <tt>**string_format**</tt> <tt>irc</tt> [String encoding](#user-content-string_format)
* <tt>**server**</tt> Container for the server settings, can optionally have a value in the form _host:port_ (REQUIRED)
	* <tt>**host**</tt> Host name/address for the IRC server
	* <tt>**port**</tt> <tt>6667</tt> Port number
	* <tt>**network**</tt> Network name (TODO)
	* <tt>**password**</tt> Server password
* <tt>**groups**</tt> Container to define authorization groups
	* <tt>_name_</tt> <tt>[_inherits_]</tt> Defines a group called _name_ which inherits the permissions of groups specified in _ingerits_. (Note that defining groups is optional, they are added automatically when used).
* <tt>**users**</tt> Container to add users to authorization groups
	* <tt>_User_</tt> <tt>_Groups_</tt> Add _User_ (if it starts with "!", will check the logged-in name, with "@" the host name, otherwise the nick name) to _Groups_ (a list of identifiers separated by commas or spaces)
* <tt>**buffer**</tt> Internal [buffer/flood control settings](http://tools.ietf.org/html/rfc2813#section-5.8), most likely no need to change these
	* <tt>**timer_max**</tt> <tt>10</tt> Number of seconds for the user message timer
	* <tt>**message_penalty**</tt> <tt>2</tt> Number of penalty seconds for each message
	* <tt>**bytes_penalty**</tt> <tt>120</tt> An extra second of penalty is added after these many bytes are sent to the server
	* <tt>**max_length**</tt> <tt>510</tt> Maximum message length (Excluding \r\n)
* <tt>**handlers**</tt> Container for message handlers
	* <tt>_handler_name_</tt> [[Handler definition|Config Handlers]]