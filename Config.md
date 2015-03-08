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
	* <tt>**timestamp**</tt> <tt>%Y-%m-%d %T</tt> [timestamp format](#user-content-logtimestamp), empty => no timestamps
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
			* <tt>**timer_penalty**</tt> <tt>2</tt> Number of penalty seconds for each message
			* <tt>**max_length**</tt> <tt>510</tt> Maximum message length (Excluding \r\n)
* <tt>**handlers**</tt> Container for message handlers
	* <tt>_handler_name_</tt> [Handler definition](#user-content-handlers)

## Value Formats
### *.string_format
* **utf8** Plain UTF-8
* **ascii** Plain ASCII
* **ansi-utf8** ANSI-formatted UTF-8
* **ansi-ascii** ANSI-formatted ASCII
* **irc** mIRC-style formatted UTF-8 (see https://github.com/myano/jenni/wiki/IRC-String-Formatting)

### log.timestamp
http://en.cppreference.com/w/cpp/io/manip/put_time

### _log_type_
* **irc** IRC connection messages
* **dp** (TODO) Darkplaces connection messages
* **std** (TODO) Standard input
* **web** HTTP request messages
* **sys** (System messages)

## Handlers
All handlers can have the key **type** with the type of the handler, if missing the handler name is used to find the proper type (either way it's case insensitive).

* **auth** User authorization group required to trigger the handler
* <tt>**priority**</tt> <tt>0</tt> Message priority used for replies.

### SimpleAction
This is a class of handlers which perform some kind of action if the trigger is sent on a message.

Common keys: (Note that default values may be overridden by derived handlers) 

* <tt>**trigger**</tt> String triggering the action, usually the default is a lower-case version of the action name.
* <tt>**direct**</tt> <tt>0</tt> Whether the message should be explicitly sent to the bot 
	(Eg: on IRC private message or starting with _BotNick:_)

#### License
Shows licensing information. To comply to the AGPL this **must be present in some form**.
Also if you modify the bot sources you need to update **url** to point to the sources of your instance.

* <tt>**url**</tt> <tt>https://github.com/mbasaglia/Melanobot_v2</tt> Web page with the bot soruces.

#### Quit
Instructs the bot to quit.

* <tt>**message**</tt> <tt>Bye!</tt> Default quit message

#### Nick
Changes the bot nickname (intended to be used on IRC).

#### Join
Instructs the bot to join channels (intended to be used on IRC).

#### Part
Instructs the bot to part channels (intended to be used on IRC).

#### Group
Simple group that share settings across handlers, it is meant to contain SimpleAction objects.
Settings defined for the group will be copied over its elements (which can of course override them).

By default it has an empty trigger and only allows direct messages, this can be changed to allow prefixed like "!" or the like.

* <tt>**channels**</tt> A list of channels masks separated by commas or spaces, the wildcard * matches any sequence of characters and the string ! matches private messages.
* <tt>**connection**</tt> (REQUIRED) The name of the connection this handler belongs to

#### SearchVideoYoutube
(Default trigger: **video**) Search for a video on Youtube.

* <tt>**url**</tt> <tt>https://gdata.youtube.com/feeds/api/videos?alt=json&max-results=1</tt> Youtube API base URL.
* <tt>**not_found**</tt> <tt>http://www.youtube.com/watch?v=oHg5SJYRHA0</tt> Response to give when the video has not been found.

#### SearchImageGoogle
(Default trigger: **image**) Search for an image on Google Images.

#### UrbanDictionary
(Default trigger: **define**) Search for a term in Urban Dictionary.

#### SearchWebSearx
(Default trigger: **search**) Search for a web page with Searx.
* <tt>**url**</tt> <tt>https://searx.me/</tt> Base Searx URL

### IRC-Specific

#### AcceptInvite
Accepts an INVITE command to join a channel. To allow only on a specific connection, place it in a Group.

#### CtcpVersion
Replies to CTCP VERSION.

* <tt>**version**</tt> <tt>Melanobot:2.0:C++</tt>

#### CtcpSource
Replies to CTCP SOURCE. To comply to the AGPL this **must be present for irc connections**.
Also if you modify the bot sources you need to update **url** to point to the sources of your instance.

* <tt>**url**</tt> <tt>https://github.com/mbasaglia/Melanobot_v2</tt> Web page with the bot soruces.

#### CtcpUserInfo
Shows user-defined information.
* <tt>**ctcp**</tt> <tt>USERINFO</tt> CTCP command to reply too (case insensitive)
* <tt>**reply**</tt> Fixed string to be returned in replies

#### CtcpPing
Replies to CTCP PING.

#### CtcpTime
Replies to CTCP TIME.
* <tt>**format**</tt> [timestamp format](#user-content-logtimestamp)

#### Whois330
Uses an IRC 330 reply to detect authed users.
(The server sends a 330 as a reply to WHOIS, which must be triggered by some other handler)

#### WhoisCheckMe
**SimpleAction** with default trigger **checkme**. Will ask the server for WHOIS on the message sender.

#### QGetWhois/QSendWhois
Automatic auth detection on QuakeNet.
When someone joins a channel, the bot will ask Q for WHOIS on that user (Needs a Q account for the bot).
When the bot joins a channel, it will ask Q for USERS on that channel (Requires +k or better on the channel).
* <tt>**q_to**</tt> <tt>Q@CServe.quakenet.org</tt> name of the target to sends the commands to.
* <tt>**q_from**</tt> <tt>Q</tt> name of the user to detect the messages.

