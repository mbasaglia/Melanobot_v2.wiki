## Command Line
The command line option <tt>**--config** _file_</tt> can be used to select a specific configuration file, otherwise the program tries to locate one.

All configuration values can be overridden by command line options.

Eg: <tt>melanobot --connections.irc.nick=OtherNick</tt>

## Supported file formats
The config file can be in one of the following formats:
* XML
* JSON
* INI
* INFO

For more details see http://www.boost.org/doc/libs/1_55_0/doc/html/boost_propertytree/parsers.html

## Keys
Legend: <tt>**key**</tt> <tt>default value</tt> Description
* <tt>**log**</tt> Container of the log settings
	* <tt>**debug**</tt> <tt>0</tt> If 1 shows some additional information on critical errors
	* <tt>**string_format**</tt> <tt>ansi-utf8</tt> [Output string encoding](#user-content-string_format)
	* <tt>**timestamp**</tt> <tt>%Y-%m-%d %T</tt> [timestamp format](http://en.cppreference.com/w/cpp/io/manip/put_time), empty => no timestamps
	* <tt>**logfile**</tt> File to use as log (Will still output to stdout as well)
	* <tt>**verbosity**</tt> container for verbosity level
		* <tt>[_log_type_](#user-content-log_type)</tt> <tt>2</tt> higher values => more log shown
* <tt>**services**</tt> Container for service set up
	* <tt>**web**</tt> Web request service (loads automatically even if not defined here)
		* <tt>**user_agent**</tt> Change the user agent string
		* <tt>**redirects**</tt> <tt>3</tt> Maximum redirects to follor (-1 = infinite)
* <tt>**connections**</tt> Container for bot connections (REQUIRED)
	* <tt>_name_</tt> Connection block
		* <tt>**protocol irc**</tt> Protocol name (REQUIRED)
		* <tt>**nick**</tt> Bot nick (REQUIRED)
		* <tt>**channels**</tt> Channels to join (separated by spaces)
		* <tt>**modes**</tt> [User modes](http://tools.ietf.org/html/rfc2812#section-3.1.5)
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

## Value Formats
### *.string_format
* **utf8** Plain UTF-8
* **ascii** Plain ASCII
* **ansi-utf8** ANSI-formatted UTF-8
* **ansi-ascii** ANSI-formatted ASCII
* **irc** mIRC-style formatted UTF-8 (see https://github.com/myano/jenni/wiki/IRC-String-Formatting)

### _log_type_
* **irc** IRC connection messages
* **dp** (TODO) Darkplaces connection messages
* **std** (TODO) Standard input
* **web** HTTP request messages
* **sys** (System messages)
