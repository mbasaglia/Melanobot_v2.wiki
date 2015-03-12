## Handler

All handlers can have the key **type** with the type of the handler, if missing the handler name is used to find the proper type (either way it's case insensitive).

* <tt>**auth**</tt> User authorization group required to trigger the handler
* <tt>**priority**</tt> <tt>0</tt> Message priority used for replies.

## Generic

### SimpleAction
This is a class of handlers which perform some kind of action if the trigger is sent on a message.

Common keys: (Note that default values may be overridden by derived handlers) 

* <tt>**trigger**</tt> String triggering the action, usually the default is a lower-case version of the action name.
* <tt>**direct**</tt> <tt>0</tt> Whether the message should be explicitly sent to the bot 
	(Eg: on IRC private message or starting with _BotNick:_)
* <tt>**public**</tt> <tt>1</tt> Whether replies should be public (visible to all users in the channel the request has been made) or private (only visible to the user who made the request)

### Group (SimpleAction)
Simple group that share settings across handlers, it is meant to contain SimpleAction objects.
Settings defined for the group will be copied over its elements (which can of course override them).

By default it has an empty trigger and only allows direct messages, this can be changed to allow prefixed like "!" or the like.

* <tt>**channels**</tt> A list of channels masks separated by commas or spaces, the wildcard * matches any sequence of characters and the string ! matches private messages.
* <tt>**connection**</tt> The name of the connection this handler belongs to (Will discard messages from all other connections)
* <tt>**name**</tt> If present, it will show up in help
* <tt>**help_group**</tt> See the Help handler for info

## Basic

### License (SimpleAction)
Shows licensing information. To comply to the AGPL this **must be present in some form**.
Also if you modify the bot sources you need to update **url** to point to the sources of your instance.

* <tt>**url**</tt> <tt>https://github.com/mbasaglia/Melanobot_v2</tt> Web page with the bot soruces.

### Help (SimpleAction)
Shows the available handlers and how to use them to the users.

It is strongly recommended to add this handler to allow the users to know how to use the bot.

* <tt>**help_group**</tt> Shows help only for handlers in groups with a matching **help_group**

### Echo (SimpleAction)
Repeats whatever the user said.

### ServerHost (SimpleAction)
Shows the server hostname (or IP address) and port number. On IRC connections, it'll also show the network name. (Default trigger: **server**)

### Cointoss (SimpleAction)
Shows one of the given items, at random.
* <tt>**items**</tt> <tt>Heads, Tails</tt> List of items, separated by commas
* <tt>**customizable**</tt> <tt>1</tt> Whether the user can provide their own list of items

### Reply
Fixed reply to a given message.

* <tt>**trigger**</tt> (REQUIRED) Message that will trigger the reply
* <tt>**reply**</tt> (REQUIRED) Reply to give;
* <tt>**regex**</tt> <tt>0</tt> Whether **trigger** shall be treated as a regular expression. When this is enabled, _\n_ (where _n_ is a number) will be result in a sub-expression match from **trigger** and **\sender** is the name of the sender.
* <tt>**case_sensitive**</tt> <tt>1</tt> If false, matching isn't case sensitive.
* <tt>**direct**</tt> <tt>1</tt> Whether the message should be explicitly sent to the bot.

## Administration

### Quit (SimpleAction)
Instructs the bot to quit.

* <tt>**message**</tt> <tt>Bye!</tt> Default quit message

### Reconnect (SimpleAction)
Instructs the bot to reconnect.

* <tt>**message**</tt> <tt>Reconnecting...</tt> Default quit message

### Nick (SimpleAction)
Changes the bot nickname (intended to be used on IRC).

### Join (SimpleAction)
Instructs the bot to join channels (intended to be used on IRC).

### Part (SimpleAction)
Instructs the bot to part channels (intended to be used on IRC).

### AcceptInvite
Accepts a IRC INVITE command to join a channel. To allow only on a specific connection, place it in a Group.

### AdminGroup (SimpleGroup)
Manages a user group. It adds handlers to add and remove members of the group.

* <tt>**group**</tt> Group to be managed
* <tt>**auth**</tt> Permission level required to view the group members
* <tt>**edit**</tt> <tt>_same as **auth**_</tt> Permission level required to edit the group
* <tt>**ignore**</tt> Permission level at which addition/removal of that user is not performed

### FilterGroup
Discards all messages coming from a certain group.

* <tt>**auth**</tt> Users with this authorization level will be ignored.

## Search

### SearchVideoYoutube (SimpleAction)
(Default trigger: **video**) Search for a video on Youtube.

* <tt>**url**</tt> <tt>https://gdata.youtube.com/feeds/api/videos?alt=json&max-results=1</tt> Youtube API base URL.
* <tt>**not_found**</tt> <tt>http://www.youtube.com/watch?v=oHg5SJYRHA0</tt> Response to give when the video has not been found.

### SearchImageGoogle (SimpleAction)
(Default trigger: **image**) Search for an image on Google Images.

### UrbanDictionary (SimpleAction)
(Default trigger: **define**) Search for a term in Urban Dictionary.

### SearchWebSearx (SimpleAction)
(Default trigger: **search**) Search for a web page with Searx.
* <tt>**url**</tt> <tt>https://searx.me/</tt> Base Searx URL

## IRC Actions
These handlers are activated by IRC actions (JOIN/PART etc).

### IrcJoinMessage
Triggered on JOIN.
* <tt>**message**</tt> Message to be sent. It allows the following expansions:
 * %channel : channel name
 * %nick : nick of the user entering the channel
 * %host : host name of the user entering the channel
 * %name : logged-in name of the user entering the channel
* <tt>**on_self**</tt> <tt>0</tt> If true, the handler is triggered when the bot enters the channel
* <tt>**on_others**</tt> <tt>1</tt> If true, the handler is triggered when other users enter the channel

Note at least one of **on_self** and **on_others** must be true and **message** cannot be empty.

### IrcKickMessage
Triggered on KCK.
* <tt>**message**</tt> Message to be sent. It allows the following expansions:
 * %channel : channel name
 * %kicker : nick of the user who triggered the kick
 * %kicked : nick of victim of the kick
 * %message : kick message
* <tt>**on_self**</tt> <tt>0</tt> If true, the handler is triggered when the bot is the kicker
* <tt>**on_others**</tt> <tt>1</tt> If true, the handler is triggered when the kicker is some other user

Note at least one of **on_self** and **on_others** must be true and **message** cannot be empty.

### IrcKickRejoin
Joins after being kicked.
* <tt>**message**</tt> Message sent when re-joining the channel (optional)
 * %channel : channel name
 * %kicker : nick of the user who triggered the kick
 * %message : kick message

## IRC CTCP
These are to be used for IRC connections to enable CTCP support.

### CtcpVersion
Replies to CTCP VERSION.

* <tt>**version**</tt> <tt>Melanobot:2.0:C++</tt>

### CtcpSource
Replies to CTCP SOURCE. To comply to the AGPL this **must be present for irc connections**.
Also if you modify the bot sources you need to update **url** to point to the sources of your instance.

* <tt>**url**</tt> <tt>https://github.com/mbasaglia/Melanobot_v2</tt> Web page with the bot soruces.

### CtcpClientInfo
Replies to CTCP CLIENTINFO showing help about available CTCP commands.

It is strongly recommended to add this handler to allow the users to know how to use the bot.

### CtcpUserInfo
Shows user-defined information.
* <tt>**ctcp**</tt> <tt>USERINFO</tt> CTCP command to reply too (case insensitive)
* <tt>**reply**</tt> Fixed string to be returned in replies
* <tt>**clientinfo**</tt> String to show on CLIENTINFO

### CtcpPing
Replies to CTCP PING.

### CtcpTime
Replies to CTCP TIME.
* <tt>**format**</tt> <tt>%c %Z</tt> [timestamp format](http://en.cppreference.com/w/cpp/io/manip/put_time)

## IRC User recognition
These handlers are used to recognized authed users on IRC.

### Whois330
Uses an IRC 330 reply to detect authed users.
(The server sends a 330 as a reply to WHOIS, which must be triggered by some other handler)

### WhoisCheckMe (SimpleAction)
**SimpleAction** with default trigger **checkme**. Will ask the server for WHOIS on the message sender.

### QGetWhois/QSendWhois
Automatic auth detection on QuakeNet.
When someone joins a channel, the bot will ask Q for WHOIS on that user (Needs a Q account for the bot).
When the bot joins a channel, it will ask Q for USERS on that channel (Requires +k or better on the channel).
* <tt>**q_to**</tt> <tt>Q@CServe.quakenet.org</tt> name of the target to sends the commands to.
* <tt>**q_from**</tt> <tt>Q</tt> name of the user to detect the messages.

## Fun Stuff

### Morse (SimpleAction)
Translates to/from morse code.

### ReverseText (SimpleAction)
Turns ASCII text upside-down. (Default trigger: **reverse**)

### ChuckNorris (SimpleAction)
Jack Norris jokes. (Default trigger: **norris**)

### RenderPony (SimpleAction)
Draws My Little Pony ASCII art. (Default trigger: **render_pony**)

* <tt>**path**</tt> Path to the rendered pony files (https://github.com/mbasaglia/ASCII-Pony/tree/master/rendered/irc)

### AnswerQuestions
Give sassy answers to any question. Will be triggered by messages ending in a question mark.

* <tt>**firect**</tt> <tt>1</tt> Whether it shall be triggered only by direct messages


