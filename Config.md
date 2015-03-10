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
	* <tt>_name_</tt> Connection block, format depends on the type of connection
		* [[IRC Connection]]
		* [[Darkplaces Connection]]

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
